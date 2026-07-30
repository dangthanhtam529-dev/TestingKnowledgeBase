---
title: Playwright 处理 el-upload 图片上传用 set_input_files
created: 2026-06-23
tags: [#经验, #Playwright, #ElementPlus, #上传]
type: 经验
status: 完成
confidence: ⭐⭐⭐
---

# Playwright 处理 el-upload 图片上传用 set_input_files

> el-upload 组件的隐藏 `<input type="file">` 可以直接用 Playwright 的 set_input_files 操作

## 一、为什么

Element Plus 的 `el-upload` 组件渲染后，页面上有一个隐藏的 `<input type="file">`：
```html
<input type="file" class="el-upload__input" tabindex="-1" />
```

手动点击上传按钮 → 弹文件选择框 → Playwright 无法操作原生对话框。

## 二、怎么做

```python
# 1. 直接对隐藏的 file input 设置文件
page.locator(".el-upload__input").set_input_files("path/to/image.png")

# 2. 等上传完成（图片卡片出现）
page.locator(".el-upload-list__item").last.wait_for(state="visible", timeout=15000)
```

**生成测试图片**：
```python
from PIL import Image
img = Image.new("RGB", (200, 200), color=(70, 130, 180))
img.save("test_image.png")
```

**完整流程**：
```python
def upload_image(self, image_path: Path):
    # 设置文件到隐藏 input
    self.page.locator(".el-upload__input").set_input_files(str(image_path))
    # 等待上传完成
    self.page.locator(".el-upload-list__item").last.wait_for(state="visible", timeout=15000)
```

## 三、反例（千万别这么干）

```python
# ❌ 试图点击上传按钮（会弹原生文件选择框，Playwright 无法操作）
page.locator(".el-upload--picture-card").click()

# ❌ 不等上传完成就提交表单
page.locator(".el-upload__input").set_input_files("image.png")
page.locator("button:has-text('确定')").click()  # 图片还没上传完
```

## 四、适用范围

- ✅ Element Plus el-upload 组件
- ✅ 任何有隐藏 `<input type="file">` 的上传场景
- ❌ 需要拖拽上传的场景（用 `page.dispatch_event`）

## 五、关联

- [[MiMo v2.5 推理模型识别验证码必须加 system message]]

---

## 元信息

- **创建时间**：2026-06-23
- **来源**：ui-test-framework 护理项目图片上传
- **可信度**：⭐⭐⭐（已验证通过）
