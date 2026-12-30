<script setup>
import { ref, onMounted } from 'vue'
import { data } from './errors.data.ts'
import ErrorsTable from './ErrorsTable.vue'

const highlight = ref()
onMounted(() => {
  highlight.value = location.hash.slice(1)
})
</script>

# مرجع کدهای خطای پروداکشن {#error-reference}

## خطاهای زمان اجرا {#runtime-errors}

در بیلدهای پروداکشن، آرگومان سوم که به APIهای مدیریت خطای زیر داده می‌شود، به جای رشته‌ی کامل اطلاعات، یک کد کوتاه خواهد بود:

- [`app.config.errorHandler`](/api/application#app-config-errorhandler)
- [`onErrorCaptured`](/api/composition-api-lifecycle#onerrorcaptured) (Composition API)
- [`errorCaptured`](/api/options-lifecycle#errorcaptured) (Options API)

جدول زیر کدها را به رشته‌های کامل اطلاعات اصلی آن‌ها نگاشت می‌کند.

<ErrorsTable kind="runtime" :errors="data.runtime" :highlight="highlight" />

## خطاهای کامپایلر {#compiler-errors}

جدول زیر نگاشت کدهای خطای کامپایلر در پروداکشن به پیام‌های اصلی آن‌ها را ارائه می‌دهد.

<ErrorsTable kind="compiler" :errors="data.compiler" :highlight="highlight" />
