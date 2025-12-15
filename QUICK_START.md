# 🚀 Quick Start Guide - File Upload Feature

## Upload Files to a Profile

### Using cURL
```bash
curl -X POST http://localhost:5000/api/forms/CVM2500001/attachments \
  -F "attachments=@photo.jpg" \
  -F "attachments=@resume.pdf"
```

### Using JavaScript/Fetch
```javascript
const formData = new FormData();
formData.append('attachments', fileInput.files[0]);
formData.append('attachments', fileInput.files[1]);

fetch('http://localhost:5000/api/forms/CVM2500001/attachments', {
  method: 'POST',
  body: formData
})
.then(res => res.json())
.then(data => console.log(data));
```

### Using Test Page
1. Open `test-upload.html` in browser
2. Enter User ID
3. Select/drag files
4. Click Upload

## Access Uploaded Files
```
http://localhost:5000/uploads/{filename}
```

## Limits
- Max files: 10 per request
- Max size: 10MB per file
- Supported: Images, PDFs, Docs, Archives

## Response Example
```json
{
  "success": true,
  "message": "2 file(s) uploaded successfully",
  "data": {
    "userId": "CVM2500001",
    "totalAttachments": 2
  }
}
```

---
📖 Full documentation: `FILE_UPLOAD_DOCUMENTATION.md`
📋 Implementation details: `UPLOAD_FEATURE_SUMMARY.md`
