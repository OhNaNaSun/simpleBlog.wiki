[api](http://nodeapi.ucdok.com/#/api/crypto.html)
# 加密（Crypto）

稳定度: 2 - 不稳定；正在讨论未来版本的API变动。会尽量减少重大变动的发生。详见下文。

使用 require('crypto') 来调用该模块。

**crypto模块提供在HTTPS或HTTP连接中封装安全凭证的方法.**

它提供OpenSSL中的一系列哈希方法，包括hmac、cipher、decipher、签名和验证等方法的封装。


### crypto.createHash(algorithm)
创建并返回一个哈希对象，一个使用所给算法的用于生成摘要的加密哈希。

algorithm 取决与平台上所安装的 OpenSSL 版本所支持的算法。比如 'sha1'、'md5'、'sha256'、'sha512' 等等。在最近的发行版本中，openssl list-message-digest-algorithms 会显示可用的摘要算法。

例子：这段程序会计算出一个文件的 sha1 摘要值。
```javascript
s.on('end', function() {
  var d = shasum.digest('hex');
  console.log(d + '  ' + filename);
});
```

# 类: Hash

创建数据哈希摘要的类。

它是一个既可读又可写的流。所写入的数据会被用作计算哈希。当流的可写端终止后，使用 read() 方法来获取计算得的哈希摘要。同时也支持旧有的 update 和 digest 方法。

通过 crypto.createHash 返回。

### hash.update(data, [input_encoding])

通过提供的数据更新哈希对象，可以通过input_encoding指定编码为'utf8'、'ascii'或者 'binary'。如果没有指定编码，将作为二进制数据（buffer）处理。

因为它是流式数据，所以可以使用不同的数据调用很多次。

### hash.digest([encoding])
计算传入的所有数据的摘要值。encoding可以是'hex'、'binary'或者'base64'，如果没有指定，会返回一个buffer对象。

注意：hash 对象在 digest() 方法被调用后将不可用。