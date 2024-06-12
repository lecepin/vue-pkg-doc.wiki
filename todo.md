:::demo src=../src/demo1.vue

中的 import 相对路径还是依赖 project 目录为基准，此处要在 vite load/transform 处修正。

src 下无法触发 构建