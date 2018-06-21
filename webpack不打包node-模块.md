express 模块引入了node 的api，但那些并不需要打包
如果打包了webpack 有警告提示
```
WARNING in ./node_modules/express/lib/view.js
81:13-25 Critical dependency: the request of a dependency is an expression
 @ ./node_modules/express/lib/view.js
 @ ./node_modules/express/lib/application.js
 @ ./node_modules/express/lib/express.js
 @ ./node_modules/express/index.js
 @ ./server/server.tsx
```
通过设置webpack的externals 属性讲node 借口 设置为外部环境 不需要打包
方法1：通过脚本遍历node API 再设置到externals
```
var fs = require('fs');
var nodeModules = {};
fs.readdirSync(path.resolve(__dirname, 'node_modules'))
    .filter(x => ['.bin'].indexOf(x) === -1)
    .forEach(mod => { nodeModules[mod] = `commonjs ${mod}`; });
// 设置属性
externals = nodeModules
```
方法2：通过webpack-node-externals 插件获取node API
```
const nodeExternals = require('webpack-node-externals');
// 设置属性
externals: [nodeExternals()],
```