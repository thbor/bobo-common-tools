一.如何打包一个公共组件库给其他项目使用？（发一个npm包）
1.新建一个react tsx项目，在src下新建index.ts文件
并新增代码：export const print = () => {console.log('this is bobo test')}
2.配置package.json
"name": "tools-common-bobo",    //包名
"main": "dist/index.js",        //主文件，导出用的
"types": "dist/index.d.js",     //主文件的类型
"scripts": {
    "build": "tsc"              //打包命令
},
3.配置tsconfig.json
改为esModule方式：
"verbatimModuleSyntax": false,  //去掉commonjs
"esModuleInterop": true,        //设置为esmodule
4.去npmjs.com注册一个账号，并通过2FA或accessToken设置2FA
5.设置accessToken
npm config set //registry.npmjs.org/:_authToken={accessToken}
6.发包
切换到官方源 ：npm config set registry https://registry.npmjs.org/
npm publish
7.在使用的项目中install tools-common-bobo
import {print} from "tools-common-bobo"
print()