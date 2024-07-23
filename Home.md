VUE


安装cli
npm install -g @vue/cli

创建应用
vue create my-app

运行
npm run serve

安装UI组件
npm i element-ui -S

使用UI组件
import ElementUI from 'element-ui'
import 'element-ui/lib/theme-chalk/index.css'

Vue.use(ElementUI)

部分引入
npm install babel-plugin-component -D

配置
module.exports = {
  presets: [
    '@vue/cli-plugin-babel/preset',
    ['@babel/preset-env', { modules: false }],
  ],
  plugins: [
    [
      'component',
      {
        libraryName: 'element-ui',
        styleLibraryName: 'theme-chalk',
      },
    ],
  ],
}

使用
import { Button, Select } from 'element-ui';
 Vue.use(Button)
 Vue.use(Select)


Router

npm install vue-router@3.6.5


