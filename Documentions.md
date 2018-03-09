
### 获取可使用的所有模块
`GET /`
返回所有可使用模块，格式如下：
```
{
  "module_crawl":"https://api.uzpeng.top/crawl",
  "documentation_url":"https://github.com/UZPENG/Crawler-Demo/wiki/Documentions"
}
```
### 获取指定模块下的可使用api
`GET /<module_name>`
返回指定模块下的可使用API，格式如下：
```
{
  "car_list_url":"https://api.uzpeng.top/crawl/car",
  "documentation_url":"https://github.com/UZPENG/Crawler-Demo/wiki/Documentions"
}
```
### 获取车辆的列表
`GET /crawl/car?limit=<page size>&offset=<offset>`
参数`limit`必须是`[10,20,30]`中的一个，参数`offset`必须是`10`的倍数，默认参数是`limit=30 offset=0`
返回格式如下：
```
[
    {
        "id": "1",
        "name": "凯迪拉克ATS-L 2017款 28T 技术型",
        "mileage": "2.2",
        "year": "2016",
        "loc": "武汉",
        "origin_price": 32.4,
        "discount_price": 21.8,
        "img_url": "https://image.guazistatic.com/gz01180126/15/43/10ef065d9cae03a2589d6095fbd425f4.jpg@base@tag=imgScale&w=287&h=192&c=1&m=2&q=88"
    }
]
```