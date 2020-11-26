### vue js eslint-loader autofix 설정 (vue-cli로 만든 프로젝트에서 webpack 설정하는법)
vscode에서 save할때마다 eslint, prettier autofix가 되는데 vue js에서는 waring error가 났다.
![image](https://user-images.githubusercontent.com/26531678/100380503-55d2cb80-305a-11eb-8d7e-204c5c01fbba.png)

vscode setting에서 ``editor.formatOnSave: true`` 설정을 해줘도 error가 계속 났다.

eslint-loader에서 에러가 나는 것을 보고 내장된 webpack loader에 eslint-loader가 있는 것으로 생각되어서 검색을 해보니,
``vue.config.js``에서 loader 설정을 바꿔줄수 있었다.
```vue
// vue.config.js
module.exports = {
    chainWebpack: config => {
        config.module
          .rule('eslint')
          .use('eslint-loader')
          .loader('eslint-loader')
          .tap(options => {
              options.fix = true
              return options
          })
      }
}
```

다음과 같이 autofix를 해주는 옵션을 적용하니 error가 더이상 안뜨게 되었다.

### reference
* https://medium.com/@kozyreva.hanna/vue-project-with-vue-cli3-eslint-prettier-in-vs-code-1e59d686eb93
* https://cli.vuejs.org/guide/webpack.html#modifying-options-of-a-loader
* https://stegriff.co.uk/upblog/how-to-change-webpack-settings-set-by-vue-cli/
