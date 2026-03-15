# 任务：截图与 OCR 服务

## 模块定位
提供图片上传、存储和 OCR 识别能力。为截图答疑和跟课模式提供基础设施支持。

## 前置依赖
- 01_后端项目脚手架

## 本模块负责的文件

```
server/app/
├── schemas/ocr.py           # Schema
├── api/v1/ocr.py            # 路由
└── services/ocr.py          # OCR 和文件处理逻辑
```

## 外部依赖
- PaddleOCR (paddleocr Python包)
- Pillow (图片处理)

## API 端点

### POST /api/v1/ocr/upload
上传图片。
```
Content-Type: multipart/form-data
- image: File (JPEG/PNG, 最大10MB)
```

逻辑：
1. 校验文件类型和大小
2. 生成唯一文件名 (UUID + 原始扩展名)
3. 保存到 uploads/ 目录，按日期子目录组织: uploads/2026/03/14/uuid.jpg
4. 返回访问 URL

返回：
```json
{
  "url": "/uploads/2026/03/14/abc123.jpg",
  "filename": "abc123.jpg",
  "size": 102400,
  "content_type": "image/jpeg"
}
```

### POST /api/v1/ocr/recognize
上传图片并执行 OCR。
```
Content-Type: multipart/form-data
- image: File
```

返回：
```json
{
  "text": "1. 求 lim(x→0) sin(x)/x\n2. 证明...",
  "blocks": [
    {
      "text": "1. 求 lim(x→0) sin(x)/x",
      "confidence": 0.95,
      "position": [[10,20], [300,20], [300,50], [10,50]]
    }
  ],
  "image_url": "/uploads/2026/03/14/abc123.jpg"
}
```

## OCR 服务实现

```python
import os
from paddleocr import PaddleOCR

class OCRService:
    _instance = None
    
    def __init__(self):
        # 使用单例模式避免重复加载模型
        self.ocr = PaddleOCR(
            use_angle_cls=True,
            lang='ch',
            use_gpu=False,      # 默认CPU，有GPU可改True
            show_log=False,
        )
    
    @classmethod
    def get_instance(cls):
        if cls._instance is None:
            cls._instance = cls()
        return cls._instance
    
    async def recognize(self, image_path: str) -> str:
        """
        识别图片文字，返回拼接的纯文本。
        使用 run_in_executor 避免阻塞事件循环。
        """
        import asyncio
        loop = asyncio.get_event_loop()
        result = await loop.run_in_executor(None, self._do_ocr, image_path)
        return result
    
    def _do_ocr(self, image_path: str) -> str:
        result = self.ocr.ocr(image_path, cls=True)
        if not result or not result[0]:
            return ""
        texts = []
        for line in result[0]:
            text = line[1][0]
            texts.append(text)
        return "\n".join(texts)
    
    async def recognize_with_detail(self, image_path: str) -> list[dict]:
        """
        识别文字并返回详细信息（文本、置信度、位置）。
        """
        import asyncio
        loop = asyncio.get_event_loop()
        result = await loop.run_in_executor(None, self._do_ocr_detail, image_path)
        return result
    
    def _do_ocr_detail(self, image_path: str) -> list[dict]:
        result = self.ocr.ocr(image_path, cls=True)
        if not result or not result[0]:
            return []
        blocks = []
        for line in result[0]:
            blocks.append({
                "text": line[1][0],
                "confidence": float(line[1][1]),
                "position": line[0],
            })
        return blocks
```

## 文件存储服务

```python
class FileStorageService:
    def __init__(self, upload_dir: str):
        self.upload_dir = upload_dir
    
    async def save_upload(self, file: UploadFile) -> str:
        """
        保存上传文件，返回相对URL路径。
        文件组织: uploads/YYYY/MM/DD/uuid.ext
        """
        # 1. 校验文件类型 (白名单: jpeg, jpg, png, gif, webp)
        # 2. 校验文件大小
        # 3. 生成存储路径
        # 4. 写入文件
        # 5. 返回相对路径
    
    def get_full_path(self, relative_url: str) -> str:
        """相对URL转绝对路径"""
```

## 安全要求
- 文件类型白名单校验（仅允许图片格式）
- 文件大小限制（默认 10MB）
- 文件名使用 UUID，不使用原始文件名（防止路径遍历）
- 上传目录与应用代码目录隔离
- 不执行上传文件中的任何代码

## 静态文件服务
在 FastAPI main.py 中挂载静态文件：
```python
from fastapi.staticfiles import StaticFiles
app.mount("/uploads", StaticFiles(directory=settings.UPLOAD_DIR), name="uploads")
```

## 验收标准
1. 图片上传成功并可通过 URL 访问
2. OCR 识别中文文字准确
3. OCR 识别数学题目内容基本可用
4. 文件按日期目录正确组织
5. 文件类型和大小校验生效
6. OCR 单例不重复加载模型
7. PaddleOCR 不阻塞 FastAPI 事件循环
