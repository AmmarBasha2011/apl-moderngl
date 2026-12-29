Last updated: 2026-12-02

# مكتبة moderngl للغة APL

رسوميات OpenGL الحديثة. كلمات عربية للغة APL تلف حزمة Python الحقيقية `moderngl`.

## التثبيت

```
عمار مكتبة تحميل moderngl
```

أو من داخل مشروعك:

```apl
استورد moderngl
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `moderngl`، فلازم تكون متسطبة:

```
pip install moderngl
```

## الكلمات اللي بتضيفها

**243 عنصراً عربياً** (الدوال: 133، الثوابت: 110).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `مودرن_جي_إل_إنشاء_ستاندالون_كونتيكست` | `moderngl.create_standalone_context` | دالة |
| `مودرن_جي_إل_إنشاء_كونتيكست` | `moderngl.create_context` | دالة |
| `مودرن_جي_إل_باكاجير_يمبورتس` | `moderngl.packager_imports` | دالة |
| `مودرن_جي_إل_بروجرام` | `moderngl.Program` | دالة |
| `مودرن_جي_إل_بروجرام_جلب` | `moderngl.Program.get` | دالة |
| `مودرن_جي_إل_بروجرام_دراو_ميش_تاسكس` | `moderngl.Program.draw_mesh_tasks` | دالة |
| `مودرن_جي_إل_بروجرام_دراو_ميش_تاسكس_ينديريكت` | `moderngl.Program.draw_mesh_tasks_indirect` | دالة |
| `مودرن_جي_إل_بروجرام_دراو_ميش_تاسكس_ينديريكت_عدد` | `moderngl.Program.draw_mesh_tasks_indirect_count` | دالة |
| `مودرن_جي_إل_بروجرام_ريليس` | `moderngl.Program.release` | دالة |
| `مودرن_جي_إل_بوفير` | `moderngl.Buffer` | دالة |
| `مودرن_جي_إل_بوفير_اسيجن` | `moderngl.Buffer.assign` | دالة |
| `مودرن_جي_إل_بوفير_اقرأ` | `moderngl.Buffer.read` | دالة |
| `مودرن_جي_إل_بوفير_اقرأ_تشونكس` | `moderngl.Buffer.read_chunks` | دالة |
| `مودرن_جي_إل_بوفير_اقرأ_تشونكس_ينتو` | `moderngl.Buffer.read_chunks_into` | دالة |
| `مودرن_جي_إل_بوفير_اقرأ_ينتو` | `moderngl.Buffer.read_into` | دالة |
| `مودرن_جي_إل_بوفير_اكتب` | `moderngl.Buffer.write` | دالة |
| `مودرن_جي_إل_بوفير_اكتب_تشونكس` | `moderngl.Buffer.write_chunks` | دالة |
| `مودرن_جي_إل_بوفير_امسح` | `moderngl.Buffer.clear` | دالة |
| `مودرن_جي_إل_بوفير_بيند` | `moderngl.Buffer.bind` | دالة |
| `مودرن_جي_إل_بوفير_بيند_إلى_ستوراج_بوفير` | `moderngl.Buffer.bind_to_storage_buffer` | دالة |
| `مودرن_جي_إل_بوفير_بيند_إلى_ونيفورم_بلوك` | `moderngl.Buffer.bind_to_uniform_block` | دالة |
| `مودرن_جي_إل_بوفير_ريليس` | `moderngl.Buffer.release` | دالة |
| `مودرن_جي_إل_بوفير_ورفان` | `moderngl.Buffer.orphan` | دالة |
| `مودرن_جي_إل_تيكستور` | `moderngl.Texture` | دالة |
| `مودرن_جي_إل_تيكستور_3_D` | `moderngl.Texture3D` | دالة |
| `مودرن_جي_إل_تيكستور_3_D_اقرأ` | `moderngl.Texture3D.read` | دالة |
| `مودرن_جي_إل_تيكستور_3_D_اقرأ_ينتو` | `moderngl.Texture3D.read_into` | دالة |
| `مودرن_جي_إل_تيكستور_3_D_اكتب` | `moderngl.Texture3D.write` | دالة |
| `مودرن_جي_إل_تيكستور_3_D_بويلد_ميبمابس` | `moderngl.Texture3D.build_mipmaps` | دالة |
| `مودرن_جي_إل_تيكستور_3_D_بيند_إلى_يماج` | `moderngl.Texture3D.bind_to_image` | دالة |
| `مودرن_جي_إل_تيكستور_3_D_جلب_هاندل` | `moderngl.Texture3D.get_handle` | دالة |
| `مودرن_جي_إل_تيكستور_3_D_ريليس` | `moderngl.Texture3D.release` | دالة |
| `مودرن_جي_إل_تيكستور_3_D_وس` | `moderngl.Texture3D.use` | دالة |
| `مودرن_جي_إل_تيكستور_اري` | `moderngl.TextureArray` | دالة |
| `مودرن_جي_إل_تيكستور_اري_اقرأ` | `moderngl.TextureArray.read` | دالة |
| `مودرن_جي_إل_تيكستور_اري_اقرأ_ينتو` | `moderngl.TextureArray.read_into` | دالة |
| `مودرن_جي_إل_تيكستور_اري_اكتب` | `moderngl.TextureArray.write` | دالة |
| `مودرن_جي_إل_تيكستور_اري_بويلد_ميبمابس` | `moderngl.TextureArray.build_mipmaps` | دالة |
| `مودرن_جي_إل_تيكستور_اري_بيند_إلى_يماج` | `moderngl.TextureArray.bind_to_image` | دالة |
| `مودرن_جي_إل_تيكستور_اري_جلب_هاندل` | `moderngl.TextureArray.get_handle` | دالة |
| `مودرن_جي_إل_تيكستور_اري_ريليس` | `moderngl.TextureArray.release` | دالة |
| `مودرن_جي_إل_تيكستور_اري_وس` | `moderngl.TextureArray.use` | دالة |
| `مودرن_جي_إل_تيكستور_اقرأ` | `moderngl.Texture.read` | دالة |
| `مودرن_جي_إل_تيكستور_اقرأ_ينتو` | `moderngl.Texture.read_into` | دالة |
| `مودرن_جي_إل_تيكستور_اكتب` | `moderngl.Texture.write` | دالة |
| `مودرن_جي_إل_تيكستور_بويلد_ميبمابس` | `moderngl.Texture.build_mipmaps` | دالة |
| `مودرن_جي_إل_تيكستور_بيند_إلى_يماج` | `moderngl.Texture.bind_to_image` | دالة |
| `مودرن_جي_إل_تيكستور_جلب_هاندل` | `moderngl.Texture.get_handle` | دالة |
| `مودرن_جي_إل_تيكستور_ريليس` | `moderngl.Texture.release` | دالة |
| `مودرن_جي_إل_تيكستور_كوب` | `moderngl.TextureCube` | دالة |
| `مودرن_جي_إل_تيكستور_كوب_اقرأ` | `moderngl.TextureCube.read` | دالة |
| `مودرن_جي_إل_تيكستور_كوب_اقرأ_ينتو` | `moderngl.TextureCube.read_into` | دالة |
| `مودرن_جي_إل_تيكستور_كوب_اكتب` | `moderngl.TextureCube.write` | دالة |
| `مودرن_جي_إل_تيكستور_كوب_بويلد_ميبمابس` | `moderngl.TextureCube.build_mipmaps` | دالة |
| `مودرن_جي_إل_تيكستور_كوب_بيند_إلى_يماج` | `moderngl.TextureCube.bind_to_image` | دالة |
| `مودرن_جي_إل_تيكستور_كوب_جلب_هاندل` | `moderngl.TextureCube.get_handle` | دالة |
| `مودرن_جي_إل_تيكستور_كوب_ريليس` | `moderngl.TextureCube.release` | دالة |
| `مودرن_جي_إل_تيكستور_كوب_وس` | `moderngl.TextureCube.use` | دالة |
| `مودرن_جي_إل_تيكستور_وس` | `moderngl.Texture.use` | دالة |
| `مودرن_جي_إل_جلب_كونتيكست` | `moderngl.get_context` | دالة |
| `مودرن_جي_إل_ديتيكت_فورمات` | `moderngl.detect_format` | دالة |
| `مودرن_جي_إل_رينديربوفير` | `moderngl.Renderbuffer` | دالة |
| `مودرن_جي_إل_رينديربوفير_ريليس` | `moderngl.Renderbuffer.release` | دالة |
| `مودرن_جي_إل_سامبلير` | `moderngl.Sampler` | دالة |
| `مودرن_جي_إل_سامبلير_اسيجن` | `moderngl.Sampler.assign` | دالة |
| `مودرن_جي_إل_سامبلير_امسح` | `moderngl.Sampler.clear` | دالة |
| `مودرن_جي_إل_سامبلير_ريليس` | `moderngl.Sampler.release` | دالة |
| `مودرن_جي_إل_سامبلير_وس` | `moderngl.Sampler.use` | دالة |
| `مودرن_جي_إل_سكوب` | `moderngl.Scope` | دالة |
| `مودرن_جي_إل_سكوب_ريليس` | `moderngl.Scope.release` | دالة |
| `مودرن_جي_إل_فراميبوفير` | `moderngl.Framebuffer` | دالة |
| `مودرن_جي_إل_فراميبوفير_اقرأ` | `moderngl.Framebuffer.read` | دالة |
| `مودرن_جي_إل_فراميبوفير_اقرأ_ينتو` | `moderngl.Framebuffer.read_into` | دالة |
| `مودرن_جي_إل_فراميبوفير_امسح` | `moderngl.Framebuffer.clear` | دالة |
| `مودرن_جي_إل_فراميبوفير_ريليس` | `moderngl.Framebuffer.release` | دالة |
| `مودرن_جي_إل_فراميبوفير_وس` | `moderngl.Framebuffer.use` | دالة |
| `مودرن_جي_إل_فيرتيكس_اري` | `moderngl.VertexArray` | دالة |
| `مودرن_جي_إل_فيرتيكس_اري_بيند` | `moderngl.VertexArray.bind` | دالة |
| `مودرن_جي_إل_فيرتيكس_اري_ترانسفورم` | `moderngl.VertexArray.transform` | دالة |
| `مودرن_جي_إل_فيرتيكس_اري_ريليس` | `moderngl.VertexArray.release` | دالة |
| `مودرن_جي_إل_فيرتيكس_اري_ريندير` | `moderngl.VertexArray.render` | دالة |
| `مودرن_جي_إل_فيرتيكس_اري_ريندير_ينديريكت` | `moderngl.VertexArray.render_indirect` | دالة |
| `مودرن_جي_إل_كومبوت_شادير` | `moderngl.ComputeShader` | دالة |
| `مودرن_جي_إل_كومبوت_شادير_جلب` | `moderngl.ComputeShader.get` | دالة |
| `مودرن_جي_إل_كومبوت_شادير_ريليس` | `moderngl.ComputeShader.release` | دالة |
| `مودرن_جي_إل_كومبوت_شادير_شغّل` | `moderngl.ComputeShader.run` | دالة |
| `مودرن_جي_إل_كومبوت_شادير_شغّل_ينديريكت` | `moderngl.ComputeShader.run_indirect` | دالة |
| `مودرن_جي_إل_كونتيكست` | `moderngl.Context` | دالة |
| `مودرن_جي_إل_كونتيكست_امسح` | `moderngl.Context.clear` | دالة |
| `مودرن_جي_إل_كونتيكست_امسح_سامبليرس` | `moderngl.Context.clear_samplers` | دالة |
| `مودرن_جي_إل_كونتيكست_امسح_يرورس` | `moderngl.Context.clear_errors` | دالة |
| `مودرن_جي_إل_كونتيكست_انسخ_بوفير` | `moderngl.Context.copy_buffer` | دالة |
| `مودرن_جي_إل_كونتيكست_انسخ_فراميبوفير` | `moderngl.Context.copy_framebuffer` | دالة |
| `مودرن_جي_إل_كونتيكست_بروجرام` | `moderngl.Context.program` | دالة |
| `مودرن_جي_إل_كونتيكست_بوفير` | `moderngl.Context.buffer` | دالة |
| `مودرن_جي_إل_كونتيكست_تيكستور` | `moderngl.Context.texture` | دالة |
| `مودرن_جي_إل_كونتيكست_تيكستور_3_د` | `moderngl.Context.texture3d` | دالة |
| `مودرن_جي_إل_كونتيكست_تيكستور_اري` | `moderngl.Context.texture_array` | دالة |
| `مودرن_جي_إل_كونتيكست_تيكستور_كوب` | `moderngl.Context.texture_cube` | دالة |
| `مودرن_جي_إل_كونتيكست_جك` | `moderngl.Context.gc` | دالة |
| `مودرن_جي_إل_كونتيكست_ديبث_تيكستور` | `moderngl.Context.depth_texture` | دالة |
| `مودرن_جي_إل_كونتيكست_ديبث_تيكستور_كوب` | `moderngl.Context.depth_texture_cube` | دالة |
| `مودرن_جي_إل_كونتيكست_ديبث_رينديربوفير` | `moderngl.Context.depth_renderbuffer` | دالة |
| `مودرن_جي_إل_كونتيكست_ديبوج_سكوب` | `moderngl.Context.debug_scope` | دالة |
| `مودرن_جي_إل_كونتيكست_ديتيكت_فراميبوفير` | `moderngl.Context.detect_framebuffer` | دالة |
| `مودرن_جي_إل_كونتيكست_ديسابل` | `moderngl.Context.disable` | دالة |
| `مودرن_جي_إل_كونتيكست_ديسابل_ديريكت` | `moderngl.Context.disable_direct` | دالة |
| `مودرن_جي_إل_كونتيكست_ريليس` | `moderngl.Context.release` | دالة |
| `مودرن_جي_إل_كونتيكست_رينديربوفير` | `moderngl.Context.renderbuffer` | دالة |
| `مودرن_جي_إل_كونتيكست_سامبلير` | `moderngl.Context.sampler` | دالة |
| `مودرن_جي_إل_كونتيكست_سكوب` | `moderngl.Context.scope` | دالة |
| `مودرن_جي_إل_كونتيكست_سيمبل_فراميبوفير` | `moderngl.Context.simple_framebuffer` | دالة |
| `مودرن_جي_إل_كونتيكست_سيمبل_فيرتيكس_اري` | `moderngl.Context.simple_vertex_array` | دالة |
| `مودرن_جي_إل_كونتيكست_فراميبوفير` | `moderngl.Context.framebuffer` | دالة |
| `مودرن_جي_إل_كونتيكست_فيرتيكس_اري` | `moderngl.Context.vertex_array` | دالة |
| `مودرن_جي_إل_كونتيكست_فينيش` | `moderngl.Context.finish` | دالة |
| `مودرن_جي_إل_كونتيكست_كور_بروفيل_تشيك` | `moderngl.Context.core_profile_check` | دالة |
| `مودرن_جي_إل_كونتيكست_كومبوت_شادير` | `moderngl.Context.compute_shader` | دالة |
| `مودرن_جي_إل_كونتيكست_كويري` | `moderngl.Context.query` | دالة |
| `مودرن_جي_إل_كونتيكست_ميموري_بارير` | `moderngl.Context.memory_barrier` | دالة |
| `مودرن_جي_إل_كونتيكست_يكستيرنال_بوفير` | `moderngl.Context.external_buffer` | دالة |
| `مودرن_جي_إل_كونتيكست_يكستيرنال_تيكستور` | `moderngl.Context.external_texture` | دالة |
| `مودرن_جي_إل_كونتيكست_يمبتي_فراميبوفير` | `moderngl.Context.empty_framebuffer` | دالة |
| `مودرن_جي_إل_كونتيكست_ينابل` | `moderngl.Context.enable` | دالة |
| `مودرن_جي_إل_كونتيكست_ينابل_ديريكت` | `moderngl.Context.enable_direct` | دالة |
| `مودرن_جي_إل_كونتيكست_ينابل_فقط` | `moderngl.Context.enable_only` | دالة |
| `مودرن_جي_إل_كونديتيونال_ريندير` | `moderngl.ConditionalRender` | دالة |
| `مودرن_جي_إل_كويري` | `moderngl.Query` | دالة |
| `مودرن_جي_إل_مجل_إنشاء_كونتيكست` | `moderngl.mgl.create_context` | دالة |
| `مودرن_جي_إل_مجل_سترسيز` | `moderngl.mgl.strsize` | دالة |
| `مودرن_جي_إل_مجل_وريتابل_بايتات` | `moderngl.mgl.writable_bytes` | دالة |
| `مودرن_جي_إل_مجل_يكسبيكتيد_حجم` | `moderngl.mgl.expected_size` | دالة |
| `مودرن_جي_إل_ينيت_كونتيكست` | `moderngl.init_context` | دالة |
| `مودرن_جي_إل_ALL_بارير_BITS` | `moderngl.ALL_BARRIER_BITS` | ثابت |
| `مودرن_جي_إل_BLEND` | `moderngl.BLEND` | ثابت |
| `مودرن_جي_إل_CULL_FACE` | `moderngl.CULL_FACE` | ثابت |
| `مودرن_جي_إل_DEPTH_TEST` | `moderngl.DEPTH_TEST` | ثابت |
| `مودرن_جي_إل_DST_ALPHA` | `moderngl.DST_ALPHA` | ثابت |
| `مودرن_جي_إل_DST_COLOR` | `moderngl.DST_COLOR` | ثابت |
| `مودرن_جي_إل_FIRST_فيرتيكس_كونفينتيون` | `moderngl.FIRST_VERTEX_CONVENTION` | ثابت |
| `مودرن_جي_إل_FUNC_ADD` | `moderngl.FUNC_ADD` | ثابت |
| `مودرن_جي_إل_FUNC_اعكس_سوبتراكت` | `moderngl.FUNC_REVERSE_SUBTRACT` | ثابت |
| `مودرن_جي_إل_FUNC_سوبتراكت` | `moderngl.FUNC_SUBTRACT` | ثابت |
| `مودرن_جي_إل_LAST_فيرتيكس_كونفينتيون` | `moderngl.LAST_VERTEX_CONVENTION` | ثابت |
| `مودرن_جي_إل_LINES` | `moderngl.LINES` | ثابت |
| `مودرن_جي_إل_LINES_ادجاسينسي` | `moderngl.LINES_ADJACENCY` | ثابت |
| `مودرن_جي_إل_LINE_LOOP` | `moderngl.LINE_LOOP` | ثابت |
| `مودرن_جي_إل_LINE_STRIP` | `moderngl.LINE_STRIP` | ثابت |
| `مودرن_جي_إل_LINE_STRIP_ادجاسينسي` | `moderngl.LINE_STRIP_ADJACENCY` | ثابت |
| `مودرن_جي_إل_MAX` | `moderngl.MAX` | ثابت |
| `مودرن_جي_إل_MIN` | `moderngl.MIN` | ثابت |
| `مودرن_جي_إل_ONE` | `moderngl.ONE` | ثابت |
| `مودرن_جي_إل_ONE_MINUS_DST_ALPHA` | `moderngl.ONE_MINUS_DST_ALPHA` | ثابت |
| `مودرن_جي_إل_ONE_MINUS_DST_COLOR` | `moderngl.ONE_MINUS_DST_COLOR` | ثابت |
| `مودرن_جي_إل_ONE_MINUS_SRC_ALPHA` | `moderngl.ONE_MINUS_SRC_ALPHA` | ثابت |
| `مودرن_جي_إل_ONE_MINUS_SRC_COLOR` | `moderngl.ONE_MINUS_SRC_COLOR` | ثابت |
| `مودرن_جي_إل_PIXEL_بوفير_بارير_BIT` | `moderngl.PIXEL_BUFFER_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_SRC_ALPHA` | `moderngl.SRC_ALPHA` | ثابت |
| `مودرن_جي_إل_SRC_COLOR` | `moderngl.SRC_COLOR` | ثابت |
| `مودرن_جي_إل_ZERO` | `moderngl.ZERO` | ثابت |
| `مودرن_جي_إل_اتوميك_كاونتير_بارير_BIT` | `moderngl.ATOMIC_COUNTER_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_باتشيس` | `moderngl.PATCHES` | ثابت |
| `مودرن_جي_إل_بروجرام_POINT_SIZE` | `moderngl.PROGRAM_POINT_SIZE` | ثابت |
| `مودرن_جي_إل_بوفير_حدّث_بارير_BIT` | `moderngl.BUFFER_UPDATE_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_بوينتس` | `moderngl.POINTS` | ثابت |
| `مودرن_جي_إل_ترانسفورم_فيدباك_بارير_BIT` | `moderngl.TRANSFORM_FEEDBACK_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_تريانجل_FAN` | `moderngl.TRIANGLE_FAN` | ثابت |
| `مودرن_جي_إل_تريانجل_STRIP` | `moderngl.TRIANGLE_STRIP` | ثابت |
| `مودرن_جي_إل_تريانجل_STRIP_ادجاسينسي` | `moderngl.TRIANGLE_STRIP_ADJACENCY` | ثابت |
| `مودرن_جي_إل_تريانجليس` | `moderngl.TRIANGLES` | ثابت |
| `مودرن_جي_إل_تريانجليس_ادجاسينسي` | `moderngl.TRIANGLES_ADJACENCY` | ثابت |
| `مودرن_جي_إل_تيكستور_FETCH_بارير_BIT` | `moderngl.TEXTURE_FETCH_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_تيكستور_حدّث_بارير_BIT` | `moderngl.TEXTURE_UPDATE_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_راستيريزير_تجاهل` | `moderngl.RASTERIZER_DISCARD` | ثابت |
| `مودرن_جي_إل_شادير_IMAGE_اكسيس_بارير_BIT` | `moderngl.SHADER_IMAGE_ACCESS_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_شادير_ستوراج_بارير_BIT` | `moderngl.SHADER_STORAGE_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_فراميبوفير_بارير_BIT` | `moderngl.FRAMEBUFFER_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_فيرتيكس_اتريب_ARRAY_بارير_BIT` | `moderngl.VERTEX_ATTRIB_ARRAY_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_كوماند_بارير_BIT` | `moderngl.COMMAND_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_كونتيكست_ALL_بارير_BITS` | `moderngl.Context.ALL_BARRIER_BITS` | ثابت |
| `مودرن_جي_إل_كونتيكست_BLEND` | `moderngl.Context.BLEND` | ثابت |
| `مودرن_جي_إل_كونتيكست_CULL_FACE` | `moderngl.Context.CULL_FACE` | ثابت |
| `مودرن_جي_إل_كونتيكست_DEPTH_TEST` | `moderngl.Context.DEPTH_TEST` | ثابت |
| `مودرن_جي_إل_كونتيكست_DST_ALPHA` | `moderngl.Context.DST_ALPHA` | ثابت |
| `مودرن_جي_إل_كونتيكست_DST_COLOR` | `moderngl.Context.DST_COLOR` | ثابت |
| `مودرن_جي_إل_كونتيكست_FIRST_فيرتيكس_كونفينتيون` | `moderngl.Context.FIRST_VERTEX_CONVENTION` | ثابت |
| `مودرن_جي_إل_كونتيكست_FUNC_ADD` | `moderngl.Context.FUNC_ADD` | ثابت |
| `مودرن_جي_إل_كونتيكست_FUNC_اعكس_سوبتراكت` | `moderngl.Context.FUNC_REVERSE_SUBTRACT` | ثابت |
| `مودرن_جي_إل_كونتيكست_FUNC_سوبتراكت` | `moderngl.Context.FUNC_SUBTRACT` | ثابت |
| `مودرن_جي_إل_كونتيكست_LAST_فيرتيكس_كونفينتيون` | `moderngl.Context.LAST_VERTEX_CONVENTION` | ثابت |
| `مودرن_جي_إل_كونتيكست_LINES` | `moderngl.Context.LINES` | ثابت |
| `مودرن_جي_إل_كونتيكست_LINES_ادجاسينسي` | `moderngl.Context.LINES_ADJACENCY` | ثابت |
| `مودرن_جي_إل_كونتيكست_LINE_LOOP` | `moderngl.Context.LINE_LOOP` | ثابت |
| `مودرن_جي_إل_كونتيكست_LINE_STRIP` | `moderngl.Context.LINE_STRIP` | ثابت |
| `مودرن_جي_إل_كونتيكست_LINE_STRIP_ادجاسينسي` | `moderngl.Context.LINE_STRIP_ADJACENCY` | ثابت |
| `مودرن_جي_إل_كونتيكست_MAX` | `moderngl.Context.MAX` | ثابت |
| `مودرن_جي_إل_كونتيكست_MIN` | `moderngl.Context.MIN` | ثابت |
| `مودرن_جي_إل_كونتيكست_ONE` | `moderngl.Context.ONE` | ثابت |
| `مودرن_جي_إل_كونتيكست_ONE_MINUS_DST_ALPHA` | `moderngl.Context.ONE_MINUS_DST_ALPHA` | ثابت |
| `مودرن_جي_إل_كونتيكست_ONE_MINUS_DST_COLOR` | `moderngl.Context.ONE_MINUS_DST_COLOR` | ثابت |
| `مودرن_جي_إل_كونتيكست_ONE_MINUS_SRC_ALPHA` | `moderngl.Context.ONE_MINUS_SRC_ALPHA` | ثابت |
| `مودرن_جي_إل_كونتيكست_ONE_MINUS_SRC_COLOR` | `moderngl.Context.ONE_MINUS_SRC_COLOR` | ثابت |
| `مودرن_جي_إل_كونتيكست_PIXEL_بوفير_بارير_BIT` | `moderngl.Context.PIXEL_BUFFER_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_كونتيكست_SRC_ALPHA` | `moderngl.Context.SRC_ALPHA` | ثابت |
| `مودرن_جي_إل_كونتيكست_SRC_COLOR` | `moderngl.Context.SRC_COLOR` | ثابت |
| `مودرن_جي_إل_كونتيكست_ZERO` | `moderngl.Context.ZERO` | ثابت |
| `مودرن_جي_إل_كونتيكست_اتوميك_كاونتير_بارير_BIT` | `moderngl.Context.ATOMIC_COUNTER_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_كونتيكست_باتشيس` | `moderngl.Context.PATCHES` | ثابت |
| `مودرن_جي_إل_كونتيكست_بروجرام_POINT_SIZE` | `moderngl.Context.PROGRAM_POINT_SIZE` | ثابت |
| `مودرن_جي_إل_كونتيكست_بوفير_حدّث_بارير_BIT` | `moderngl.Context.BUFFER_UPDATE_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_كونتيكست_بوينتس` | `moderngl.Context.POINTS` | ثابت |
| `مودرن_جي_إل_كونتيكست_ترانسفورم_فيدباك_بارير_BIT` | `moderngl.Context.TRANSFORM_FEEDBACK_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_كونتيكست_تريانجل_FAN` | `moderngl.Context.TRIANGLE_FAN` | ثابت |
| `مودرن_جي_إل_كونتيكست_تريانجل_STRIP` | `moderngl.Context.TRIANGLE_STRIP` | ثابت |
| `مودرن_جي_إل_كونتيكست_تريانجل_STRIP_ادجاسينسي` | `moderngl.Context.TRIANGLE_STRIP_ADJACENCY` | ثابت |
| `مودرن_جي_إل_كونتيكست_تريانجليس` | `moderngl.Context.TRIANGLES` | ثابت |
| `مودرن_جي_إل_كونتيكست_تريانجليس_ادجاسينسي` | `moderngl.Context.TRIANGLES_ADJACENCY` | ثابت |
| `مودرن_جي_إل_كونتيكست_تيكستور_FETCH_بارير_BIT` | `moderngl.Context.TEXTURE_FETCH_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_كونتيكست_تيكستور_حدّث_بارير_BIT` | `moderngl.Context.TEXTURE_UPDATE_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_كونتيكست_راستيريزير_تجاهل` | `moderngl.Context.RASTERIZER_DISCARD` | ثابت |
| `مودرن_جي_إل_كونتيكست_شادير_IMAGE_اكسيس_بارير_BIT` | `moderngl.Context.SHADER_IMAGE_ACCESS_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_كونتيكست_شادير_ستوراج_بارير_BIT` | `moderngl.Context.SHADER_STORAGE_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_كونتيكست_فراميبوفير_بارير_BIT` | `moderngl.Context.FRAMEBUFFER_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_كونتيكست_فيرتيكس_اتريب_ARRAY_بارير_BIT` | `moderngl.Context.VERTEX_ATTRIB_ARRAY_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_كونتيكست_كوماند_بارير_BIT` | `moderngl.Context.COMMAND_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_كونتيكست_لينير` | `moderngl.Context.LINEAR` | ثابت |
| `مودرن_جي_إل_كونتيكست_لينير_ميبماب_لينير` | `moderngl.Context.LINEAR_MIPMAP_LINEAR` | ثابت |
| `مودرن_جي_إل_كونتيكست_لينير_ميبماب_نيريست` | `moderngl.Context.LINEAR_MIPMAP_NEAREST` | ثابت |
| `مودرن_جي_إل_كونتيكست_نوثينج` | `moderngl.Context.NOTHING` | ثابت |
| `مودرن_جي_إل_كونتيكست_نيريست` | `moderngl.Context.NEAREST` | ثابت |
| `مودرن_جي_إل_كونتيكست_نيريست_ميبماب_لينير` | `moderngl.Context.NEAREST_MIPMAP_LINEAR` | ثابت |
| `مودرن_جي_إل_كونتيكست_نيريست_ميبماب_نيريست` | `moderngl.Context.NEAREST_MIPMAP_NEAREST` | ثابت |
| `مودرن_جي_إل_كونتيكست_ونيفورم_بارير_BIT` | `moderngl.Context.UNIFORM_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_كونتيكست_يليمينت_ARRAY_بارير_BIT` | `moderngl.Context.ELEMENT_ARRAY_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_لينير` | `moderngl.LINEAR` | ثابت |
| `مودرن_جي_إل_لينير_ميبماب_لينير` | `moderngl.LINEAR_MIPMAP_LINEAR` | ثابت |
| `مودرن_جي_إل_لينير_ميبماب_نيريست` | `moderngl.LINEAR_MIPMAP_NEAREST` | ثابت |
| `مودرن_جي_إل_نوثينج` | `moderngl.NOTHING` | ثابت |
| `مودرن_جي_إل_نيريست` | `moderngl.NEAREST` | ثابت |
| `مودرن_جي_إل_نيريست_ميبماب_لينير` | `moderngl.NEAREST_MIPMAP_LINEAR` | ثابت |
| `مودرن_جي_إل_نيريست_ميبماب_نيريست` | `moderngl.NEAREST_MIPMAP_NEAREST` | ثابت |
| `مودرن_جي_إل_ونيفورم_بارير_BIT` | `moderngl.UNIFORM_BARRIER_BIT` | ثابت |
| `مودرن_جي_إل_يليمينت_ARRAY_بارير_BIT` | `moderngl.ELEMENT_ARRAY_BARRIER_BIT` | ثابت |
