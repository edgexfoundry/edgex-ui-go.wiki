## 前端（Front-end）
### 如何添加一个New Page？
前端页面的开发都是独立模块，一个html的js，css都是独立绑定的，不会影响到全局，所以添加一个new page步骤如下：
1. 编辑edgex-ui-go/web/static/data/menu.json文件添加一个子菜单，参考menu.json的数据格式。
2. 在工程中edgex-ui-go/web/static/pages/目录下添加new page的html文件，在../static/js/下添加new page的js文件，在../static/css/下添加new page的css文件
3. 此时可以开发自己的子菜单内的功能。

## 后端（Back-end）
....