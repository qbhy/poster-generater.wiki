## REST API
任何 HTTP 客户端发起 http 请求即可生产相应海报
> 建议应用端做个权限管理然后转发到 poster-generater ，而不是直接开放 poster-generater 提供的接口

### 创建海报
#### POST /poster
需要 json 格式的海报参数

### 找到海报
#### GET /poster/{key}
key 值为创建海报 json 的 md5 值

### 删除海报
#### DELETE /poster/{key}
key 值为创建海报 json 的 md5 值

### 预加载网络图片
####  POST /image/load
```json
{
	"url": "图片 url",
	"update":   false
}
```
> update 表示是否强制更新该图片，如果是 false 则不重新下载