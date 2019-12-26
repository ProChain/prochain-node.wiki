# ProChain广告系统

生产地址 https://block.chain.pro/discovery-ad

## 1、区块链did身份识别

### 头像解析接口(get)
/api/v1/mainnet/decode_avatar?avatar={image_url}

**入参**

image_url传图片地址

**出参**

```json
{
    "data":{
        "result":"did:pra:LwpRDC25iJtZFLF7yKr6aL7CXfxbrZAmJx"
    },
    "message":null,
    "hasErrors":false,
    "msgCode":null,
    "success":true
}
```

**例:**

``
https://block.chain.pro/discovery-ad/api/v1/mainnet/decode_avatar?avatar=https://static.chain.pro/didavatar/demo.png
``

***头像尽可能给大尺寸 > 400x400***

### 修改技巧

+ 微信

    微信js授权、小程序授权获取头像，可将url末尾改为/132改为/0

    ``
    http://thirdwx.qlogo.cn/mmopen/vi_32/53NNP72NO8o96wYednzKdcjzz5mia4zJtVTib0jk8pY1BJibL3iaDicfNudicXwIgic0PwHibTQ8bwKBYibCygPzsZ9YM0A/132
    ``

    修改之后

    ``
    http://thirdwx.qlogo.cn/mmopen/vi_32/53NNP72NO8o96wYednzKdcjzz5mia4zJtVTib0jk8pY1BJibL3iaDicfNudicXwIgic0PwHibTQ8bwKBYibCygPzsZ9YM0A/0
    ``


+ 微博

+ 快手

+ 抖音

+ Twitter

+ 支付宝

