# 快速开始
创建一个`config.yaml`文件内容如下，然后你就可以通过`npx nanollm@latest`启动服务了
```yaml
server:
  port: 3000
```
而对于供应商的配置，完全可以在`http://localhost:3000/admin`页面中进行配置了。

# server
```yaml
server:
  port: 3000            # 监听的端口号
  ttfb_timeout: 20000   # 首包超时时间ms，如果是中转平台建议配置20s以上
  auth:
    token: sk-secret    # 可选的密码配置，配置后llm接口需用Authorization: Bearer sk-xxx请求头，而页面则需带?token=sk-xxx
```
# record
```yaml
record:
  max_size: 100         # 最多保留最近多少条请求详情，在/record页面可以查看
```
# models
## basic
模型的详细配置，基本配置有如下5项：
- `name`是nanollm对外提供服务的模型名，自己可以任意命名；
- `model`则是供应商侧的模型名，是实际发供应商请求中的model名；
- `provider`则是一个枚举，目前支持三种取值`openai-chat` `openai-responses` `anthropic`这三种接口分别对应`/chat/completions` `/responses` `/messages`;
- `base_url`供应商的接口地址，注意如果供应商有`/v1`这里需要配上；
- `api_key`供应商的token，可以写明文字符串或者用环境变量`${OPENAI_KEY}`这种写法；
```yaml
models:
  - name: gpt-5.4-a
    model: openai/gpt-5.4
    provider: openai-chat
    base_url: https://example.com/v1
    api_key: YOUR_KEY1
```

`name`和`model`可以配置`*`通配符，只能出现一次，且只能出现在最后，例如`name: gpt-*`可以匹配gpt-开头的所有模型，但是优先级低于其他准备的模型名`gpt-5.5`。
相对应的`model`中也可以用`*`，例如`name: gpt-*`配合`model: gpt-*`，两个*代表相同的字符串，等于将模型透传了。也可以直接将`name: '*'`配置兜底所有没有配置的模型都走到这个供应商里面。

## special
model中还有一些高级配置：
```yaml
models:
  - # 省略基础配置
    ttfb_timeout: 100000          # 单独指定单个模型的首包超时时间，优先级高于全局的配置
    proxy: http://127.0.0.1:7890  # 单独指定单个模型的http代理，优先级高于HTTPS_PROXY/HTTP_PROXY的环境变量
    image: false                  # 只对openai-chat供应商生效的配置，消息中content始终为字符串，不会变成数组，也就不会发多模态
                                  # 国产模型如deepseek等最好配置为false，默认是true
    ignore_invalid_history: false # 只对anthropic供应商生效的配置，历史记录中删掉一些非法消息，主要是anthropic官方api不接受thinking中没有signature
                                  # 这个配置为true，就会在发anthropic的请求中去掉thinking，如果为false则不去掉，但是会把signature设置为空字符
                                  # 因为其他协议没有等价字段，默认是true    

    headers:
      user-agent: nanollm         # 添加请求头，默认发送到下游供应商请求头只保留`user-agent`和`authorization/x-api-key`其他会被删除
                                  # 利用这个配置，可以指定发往下游的特定请求头
    body:
      temperature: 1              # body与header类似，是修改请求体，但是功能更强大，是直接解析json后，将json中的字段给替换
      store: false                # 可以直接替换或追加字段，删除可以直接配置为null，即可去掉某个字段，适合简单替换
      text: '{"verbosity":"high"}'

    # bodyExpression比body更灵活，直接注入js表达式代码来替换body，body是原请求body入参
    # 如下是对messages数组中每个元素追加一个updatedAt字段
    bodyExpression: |             
      ({                       
        ...body,
        messages: body.messages?.map((message) => ({
          ...message,
          updatedAt: Date.now()
        }))
      })
```

# fallback
兜底分组功能，配置非常简单如下，分组名+多个模型名。这里分组名也会作为一个模型对外提供服务，所以会校验分组名不能与任意模型重名。

下面配置下，如果访问`gpt-5.5`模型，会依次在这三个模型尝试，第一个失败了，会尝试第二个。
```yaml
fallback:
  gpt-5.5:
    - gpt-5.5-a
    - gpt-5.5-b
    - glm5.1
```

分组内的顺序问题：默认分组内模型的优先级按照 `max(5分钟内失败请求数 - 1, 0)`作为分数进行排序，分数越低越优先，即失败次数越少优先级越高，分数一致，按照配置文件中的先后顺序。

失败次数-1的原因是容忍一个模型偶发的失败一次，不影响分数，如果后续又失败，则分数就变成1，配在后面的模型按照优先级就会顶上来。5分钟后会清空。

# 关于转换的说明

同协议不做任何转换，直接透传，但是会记录请求响应信息到record中，方便用户debug。

