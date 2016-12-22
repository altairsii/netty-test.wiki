## Netty构建web服务器
Netty+netty-router搭建web服务器
ChannelHandler--> CombinedChannelDuplexHandler<HttpRequestDecoder,HttpResponseEncoder>
              --> HttpObjectAggregator
              --> io.netty.handler.codec.http.router.Handler（Router）
                  -->Router.GET(url,myHandlerForGet).POST(url,myHandlerForPost)
通过在netty的handler中添加处理http协议的handler支持解析http请求，通过Router动态指定url和处理该url的handler构建简单的web服务器