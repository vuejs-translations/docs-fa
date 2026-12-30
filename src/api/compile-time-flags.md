---
outline: deep
---

# فلگ‌های زمان کامپایل {#compile-time-flags}

:::tip
فلگ‌های زمان کامپایل فقط هنگام استفاده از بیلد `esm-bundler` Vue (یعنی `vue/dist/vue.esm-bundler.js`) اعمال می‌شوند.
:::

هنگام استفاده از Vue همراه با یک مرحلهٔ بیلد، می‌توان تعدادی فلگ زمان کامپایل را برای فعال یا غیرفعال کردن برخی قابلیت‌ها پیکربندی کرد. مزیت استفاده از فلگ‌های زمان کامپایل این است که قابلیت‌های غیرفعال‌شده به این روش می‌توانند از طریق tree-shaking از باندل نهایی حذف شوند.

Vue حتی اگر این فلگ‌ها به‌صراحت پیکربندی نشده باشند هم کار خواهد کرد. با این حال، توصیه می‌شود همیشه آن‌ها را پیکربندی کنید تا قابلیت‌های مربوطه در صورت امکان به‌درستی حذف شوند.

برای نحوهٔ پیکربندی آن‌ها بسته به ابزار بیلد خود، [راهنمای پیکربندی](#configuration-guides) را ببینید.

## `__VUE_OPTIONS_API__` {#VUE_OPTIONS_API}

- **پیش‌فرض:** `true`

  پشتیبانی از Options API را فعال یا غیرفعال می‌کند. غیرفعال کردن آن به باندل‌های کوچک‌تری منجر می‌شود، اما اگر کتابخانه‌های شخص ثالث به Options API وابسته باشند، ممکن است بر سازگاری با آن‌ها اثر بگذارد.

## `__VUE_PROD_DEVTOOLS__` {#VUE_PROD_DEVTOOLS}

- **پیش‌فرض:** `false`

  پشتیبانی از devtools را در بیلدهای production فعال یا غیرفعال می‌کند. این کار کد بیشتری را در باندل قرار می‌دهد، بنابراین توصیه می‌شود فقط برای اهداف اشکال‌زدایی فعال شود.

## `__VUE_PROD_HYDRATION_MISMATCH_DETAILS__` {#VUE_PROD_HYDRATION_MISMATCH_DETAILS}

- **پیش‌فرض:** `false`

  هشدارهای دقیق مربوط به عدم تطابق hydration را در بیلدهای production فعال یا غیرفعال می‌کند. این کار کد بیشتری را در باندل قرار می‌دهد، بنابراین توصیه می‌شود فقط برای اهداف اشکال‌زدایی فعال شود.

- فقط در نسخهٔ 3.4 به بعد در دسترس است

## راهنمای پیکربندی {#configuration-guides}

### Vite {#vite}

`@vitejs/plugin-vue` به‌صورت خودکار مقادیر پیش‌فرض این فلگ‌ها را فراهم می‌کند. برای تغییر مقادیر پیش‌فرض، از گزینهٔ پیکربندی [`define`](https://vite.dev/config/shared-options.html#define) در Vite استفاده کنید:

```js [vite.config.js]
import { defineConfig } from 'vite'

export default defineConfig({
  define: {
    // enable hydration mismatch details in production build
    __VUE_PROD_HYDRATION_MISMATCH_DETAILS__: 'true'
  }
})
```

### vue-cli {#vue-cli}

`@vue/cli-service` به‌صورت خودکار مقادیر پیش‌فرض برخی از این فلگ‌ها را فراهم می‌کند. برای پیکربندی یا تغییر مقادیر:

```js [vue.config.js]
module.exports = {
  chainWebpack: (config) => {
    config.plugin('define').tap((definitions) => {
      Object.assign(definitions[0], {
        __VUE_OPTIONS_API__: 'true',
        __VUE_PROD_DEVTOOLS__: 'false',
        __VUE_PROD_HYDRATION_MISMATCH_DETAILS__: 'false'
      })
      return definitions
    })
  }
}
```

### webpack {#webpack}

فلگ‌ها باید با استفاده از [DefinePlugin](https://webpack.js.org/plugins/define-plugin/) وب‌پک تعریف شوند:

```js [webpack.config.js]
module.exports = {
  // ...
  plugins: [
    new webpack.DefinePlugin({
      __VUE_OPTIONS_API__: 'true',
      __VUE_PROD_DEVTOOLS__: 'false',
      __VUE_PROD_HYDRATION_MISMATCH_DETAILS__: 'false'
    })
  ]
}
```

### Rollup {#rollup}

فلگ‌ها باید با استفاده از [@rollup/plugin-replace](https://github.com/rollup/plugins/tree/master/packages/replace) تعریف شوند:

```js [rollup.config.js]
import replace from '@rollup/plugin-replace'

export default {
  plugins: [
    replace({
      __VUE_OPTIONS_API__: 'true',
      __VUE_PROD_DEVTOOLS__: 'false',
      __VUE_PROD_HYDRATION_MISMATCH_DETAILS__: 'false'
    })
  ]
}
```
