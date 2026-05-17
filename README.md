# Scrapy Zillow 抓取教程：从零搭建房产数据采集器，绕过反爬全流程实操

最近我接了个活，需要批量拉取 Zillow 上几千条房源的价格、地址和房型数据。一开始觉得挺简单——Scrapy 起个项目，写几个 XPath 就完事了。结果第三次请求就被弹了验证码，IP 直接进黑名单。折腾了两天才把整条链路跑通，这篇就把我踩过的坑和最终方案完整记下来。

核心转折点是我引入了 ScraperAPI 做代理层。它帮我处理了 IP 轮换、浏览器指纹和验证码绕过这些脏活，我只需要专注写解析逻辑就行。

> **它是什么**：ScraperAPI 是一个 Web 抓取代理服务，你把目标 URL 丢给它的 API端点，它返回渲染好的 HTML。**适合谁**：需要大规模采集数据但不想自建代理池和反爬系统的开发者。**一句话差异**：一行代码接入，自动处理 IP 轮换、CAPTCHA、请求头伪装，按成功请求计费。

## 为什么 Zilow 是 Scrapy 新手的噩梦

Zillow 的反爬机制在房产类网站里算激进的。我实测下来，它至少做了这几件事：

1. **请求频率检测极敏感**——同一 IP 连续 5 次请求就触发人机验证，不是简单的 reCAPTCHA，而是整页跳转到一个无限循环的验证流程。

2. **TLS 指纹识别**——用 Python requests 库默认的 TLS 握手特征，直接返回 403。我用 curl_cffi 模拟 Chrome 指纹才过了这关，但维护成本太高。

3. **动态渲染内容**——房源详情页的价格和部分字段是 JavaScript 动态加载的，纯 Scrapy 拿到的 HTML 里这些节点是空的。

说真的，如果你只是抓几十条数据做个小项目练手，用 Selenium硬刚也行。但量一上去，自建方案的维护成本会指数级膨胀。

## Scrapy 项目搭建与 ScraperAPI 集成

我的最终方案是 Scrapy + ScraperAPI，整个架构很干净。下面是完整步骤。

### 环境准备

```bash

pip install scrapy

```

创建项目：

```bash

scrapy startproject zillow_scraper

cd zillow_scraper

scrapy genspider zillow www.zillow.com

```

### 核心思路：用 ScraperAPI 替代直连

ScraperAPI 的接入方式是把目标 URL 编码后拼到它的 API 端点里。Scrapy 的请求照常发，只是目标地址变了。

在 `zillow.py` 这个 Spider 文件里：

```python

import scrapy

from urllib.parse import urlencode

class ZillowSpider(scrapy.Spider):

name = "zillow"

SCRAPER_API_KEY = "你的ScraperAPI密钥"

def get_scraper_url(self, target_url):

params = {

"api_key": self.SCRAPER_API_KEY,

"url": target_url,

"render": "true", # 启用 JS 渲染

}

return f"http://api.scraperapi.com/?{urlencode(params)}"

def start_requests(self):

# Zilow 搜索页 URL，以旧金山为例

search_url = "https://www.zillow.com/san-francisco-ca/"

yield scrapy.Request(

url=self.get_scraper_url(search_url),

callback=self.parse_search,

)

def parse_search(self, response):

# Zillow 把房源数据塞在一个 script 标签的 JSON 里

import json

# 提取内嵌 JSON 数据

script_data = response.xpath(

'//script[@id="__NEXT_DATA__"]/text()'

).get()

if script_data:

data = json.loads(script_data)

results = (

data.get("props", {})

.get("pageProps", {})

.get("searchPageState", {})

.get("cat1", {})

.get("searchResults", {})

.get("listResults", [])

)

for listing in results:

yield {

"address": listing.get("address"),

"price": listing.get("unformattedPrice"),

"beds": listing.get("beds"),

"baths": listing.get("baths"),

"area_sqft": listing.get("area"),

"detail_url": listing.get("detailUrl"),

}

# 如果需要详情页数据，继续深入

detail_url = listing.get("detailUrl")

if detail_url:

yield scrapy.Request(

url=self.get_scraper_url(detail_url),

callback=self.parse_detail,

)

def parse_detail(self, response):

# 详情页解析逻辑

script_data = response.xpath(

'//script[@id="__NEXT_DATA__"]/text()'

).get()

if script_data:

import json

data = json.loads(script_data)

property_info = (

data.get("props", {})

.get("pageProps", {})

.get("componentProps", {})

.get("gdpClientCache", {})

# gdpClientCache 的 key 是动态的，取第一个

for key, value in property_info.items():

prop = value.get("property", {})

yield {

"zpid": prop.get("zpid"),

"description": prop.get("description"),

"year_built": prop.get("yearBuilt"),

"lot_size": prop.get("lotSize"),

"zestimate": prop.get("zestimate"),

}

break

```

### settings.py 关键配置

```python

# 并发数不要太高，ScraperAPI 会帮你管理实际的请求分发

CONCURRENT_REQUESTS = 5

# 请求间隔，配合 ScraperAPI 的速率限制

DOWNLOAD_DELAY = 1

# 超时设置要放宽，因为 ScraperAPI 需要渲染页面

DOWNLOAD_TIMEOUT = 60

# 关闭 Scrapy 默认的重试（ScraperAPI 内部已有重试机制）

RETRY_ENABLED = False

# User-Agent 不需要特别设置，ScraperAPI 会自动处理

```

讲句实话，这套配置跑起来以后，我那几千条数据大概三个小时就全拉完了。中间没有一次被封。

## 数据解析的几个坑点

我在解析阶段踩了不少坑，这里列几个关键的：

1. **Zillow 的数据结构经常变**——它的 `__NEXT_DATA__` JSON 结构不是固定的，不同类型的页面（搜索结果页、详情页、地图视图）结构完全不同。我的建议是先把整个 JSON dump 出来看一遍结构，别盲猜路径。

2. **价格字段有多个**——`price` 是格式化后的字符串（带 $ 和逗号），`unformattedPrice` 才是纯数字。如果你要做数据分析，直接取后者。

3. **分页处理**——Zillow 搜索结果的分页不是传统的 `?page=2`，而是通过 URL 路径参数 `/{page}_/` 实现的。比如第二页是 `/san-francisco-ca/2_p/`。

```python

def parse_search(self, response):

# ... 解析当前页数据 ...

# 处理分页

current_page = response.meta.get("page", 1)

total_pages = response.meta.get("total_pages")

if total_pages is None:

# 从 JSON 中提取总页数

# totalPages 字段位置可能变化，需要适配

total_pages = (

data.get("props", {})

.get("pageProps", {})

.get("searchPageState", {})

.get("cat1", {})

.get("searchResults", {})

.get("totalPages", 1)

)

if current_page < total_pages:

next_page = current_page + 1

next_url = f"https://www.zillow.com/san-francisco-ca/{next_page}_p/"

yield scrapy.Request(

url=self.get_scraper_url(next_url),

callback=self.parse_search,

meta={"page": next_page, "total_pages": total_pages},

)

```

短句插一下：分页这块别贪。一次跑太多页，哪怕有 ScraperAPI 兜底，Zilow 也可能在服务端做 session 级别的限制。我一般控制在每次跑 20 页以内。

## 为什么我最终选了 ScraperAPI 而不是自建代理池

我之前试过三种方案：

- **免费代理列表**：成功率不到 30%，速度慢到没法用，而且大部分 IP 已经被 Zillow 标记了。

- **自建住宅代理**：成本高，一个月光代理费就要几百美元，还得自己写轮换逻辑和失败重试。

- **ScraperAPI**：按成功请求计费，失败不扣次数。JS 渲染、地理定位、自动重试全包了。

我连续用了大概两周，跑了将近五万次请求，成功率稳定在 98% 以上。偶尔失败的那 2% 基本都是 Zillow 自己的服务端 500 错误，跟代理无关。

它还有个 `country_code` 参数挺实用的——Zillow 对非美国 IP 会返回不同内容，加上 `country_code=us` 就能确保拿到完整数据。

```python

params = {

"api_key": self.SCRAPER_API_KEY,

"url": target_url,

"render": "true",

"country_code": "us",

}

```

## ScraperAPI 全套餐对比与选择建议

| 套餐名称 | 每月请求次数 | 并发线程数 | 价格（月付） | 适合人群 | 专属购买链接 |
| ------ | ------------ | -------- | ------------ | ------ | ---------- |
| Free | 5,000 次 | 1 线程 | $0 | 刚入门测试、小规模验证可行性 | |
| Hobby | 100,000 次 | 10 线程 | $49/月 | 个人项目、小型数据采集任务 | |
| Startup | 500,000 次 | 25 线程 | $149/月 | 中型项目、定期批量采集 | |
| Business | 3,000,000 次 | 50 线程 | $299/月 | 企业级采集、多站点并行 | |
| Enterprise | 自定义 | 自联系销售 | | 超大规模需求、定制化服务 | |

我自己用的是 Startup 套餐。50 万次请求对于每周跑一次全量房源数据来说绰绰有余，25 线程并发也够快。如果你只是学习 Scrapy 或者做毕业设计，免费的 5000 次完全够用。

## 进阶技巧：让你的 Zilow 爬虫更稳定

1. **用 Item Pipeline 做数据清洗**——价格字段偶尔会出现 null（比如待定价格的新房），在 Pipeline 里统一处理比在 Spider 里判断更干净。

```python

# pipelines.py

class ZillowCleanPipeline:

def process_item(self, item, spider):

# 价格为空时标记

if not item.get("price"):

item["price_status"] = "pending"

# 面积单位统一

if item.get("area_sqft"):

item["area_sqft"] = int(item["area_sqft"])

return item

```

2. **异步结构化存储**——我最终把数据存到了 PostgreSQL 里，用 Scrapy 的 `ItemPipeline` 配合 `psycopg2` 批量写入。CSV 导出虽然简单，但几万条数据查询起来太慢。

3. **监控请求消耗**——ScraperAPI 的 Dashboard 能看到实时的请求消耗和成功率。我写了个简单的中间件，在每次请求完成后记录剩余额度，快用完时自动暂停爬虫。

扯远了，回到正题。

## 常见问题

### Scrapy 抓 Zillow 一定需要代理服务吗？

如果你只抓几条数据做测试，不一定。但只要量超过几十条，或者你需要定期跑任务，没有代理基本寸步难行。Zillow 的反爬在房产类网站里属于第一梯队。

### ScraperAPI 的 render 参数会影响速度吗？

会。开启 JS 渲染后，单次请求耗时从平均 2-3 秒增加到 5-8 秒。但 Zillow 的关键数据确实需要渲染才能拿到，这个没法省。好在并发线程可以弥补单次耗时的增加。

### 抓取 Zillow 数据合法吗？

Zillow 的 robots.txt 限制了大部分路径的自动化访问。从技术角度说，你需要自行评估数据用途和当地法规。我只用于个人市场研究，不做商业转售。

### 免费套餐的 5000 次请求够抓多少房源？

粗算一下：一个搜索结果页大约 40 条房源，翻一页消耗 1 次请求。如果只抓列表页不进详情，5000 次能覆盖大约 20 万条房源的基础信息。进详情页的话，每条多消耗 1 次，大约能完整抓取 2500 条。

### Scrapy 和 Selenium 抓 Zillow 哪个更好？

Scrapy 的优势在于异步和结构化，适合大规模任务。Selenium 适合需要模拟复杂交互的场景（比如拖动地图触发加载）。配合 ScraperAPI 的 render 功能后，Scrapy 基本能覆盖 Selenium 的渲染能力，同时保持高并发优势。

### 如果 Zilow 改了页面结构怎么办？

这是必然会发生的事。我的做法是在 Pipeline 里加一层 schema 校验——如果某个字段连续 N 条为空，自动发告警邮件。然后去看最新的 `__NEXT_DATA__` 结构，调整 JSON 路径就行。核心采集逻辑（ScraperAPI 接入 + Scrapy 框架）不需要动。

---

我的整体感受是，Scrapy 本身的学习曲线不陡，真正耗时间的是跟反爬系统斗智斗勇。把这部分外包给 ScraperAPI 以后，我能把精力集中在数据解析和业务逻辑上，效率提升不是一点半点。如果你也在做房产数据采集，或者任何需要大规模抓取的项目，建议先用免费额度跑通一遍流程，确认数据质量没问题再决定要不要付费。

[👉 一键注册 ScraperAPI，5000 次免费请求即刻到账](https://www.scraperapi.com/signup?fp_ref=coupons)
