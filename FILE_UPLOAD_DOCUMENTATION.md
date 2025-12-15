# File Upload Feature Documentation

## Overview
The matrimonial backend now supports multiple file attachments for each profile using Multer middleware.

## Features
- ✅ Upload multiple files (up to 10 files per request)
- ✅ Support for various file types: images, PDFs, documents, archives
- ✅ File size limit: 10MB per file
- ✅ Automatic file naming with timestamps
- ✅ Metadata storage in database
- ✅ Static file serving

## Supported File Types

### Images
- JPEG/JPG
- PNG
- GIF
- WebP
- SVG

### Documents
- PDF
- Microsoft Word (.doc, .docx)
- Microsoft Excel (.xls, .xlsx)
- Microsoft PowerPoint (.ppt, .pptx)

### Text Files
- Plain text (.txt)
- CSV

### Archives
- ZIP
- RAR
- 7Z

## API Endpoint

### Upload Attachments
**POST** `/api/forms/:id/attachments`

**Parameters:**
- `id` (URL parameter) - The userId of the matrimonial profile (e.g., CVM2500001)

**Request:**
- Content-Type: `multipart/form-data`
- Field name: `attachments` (can send multiple files)

**Example using cURL:**
```bash
curl -X POST http://localhost:5000/api/forms/CVM2500001/attachments \
  -F "attachments=@/path/to/photo.jpg" \
  -F "attachments=@/path/to/resume.pdf" \
  -F "attachments=@/path/to/certificate.pdf"
```

**Example using JavaScript (Fetch API):**
```javascript
const formData = new FormData();
formData.append('attachments', file1);
formData.append('attachments', file2);
formData.append('attachments', file3);

fetch('http://localhost:5000/api/forms/CVM2500001/attachments', {
  method: 'POST',
  body: formData
})
.then(response => response.json())
.then(data => console.log(data));
```

**Example using Postman:**
1. Set method to POST
2. URL: `http://localhost:5000/api/forms/CVM2500001/attachments`
3. Go to Body tab
4. Select "form-data"
5. Add key "attachments" with type "File"
6. Select multiple files
7. Send request

**Success Response (200):**
```json
{
  "success": true,
  "message": "3 file(s) uploaded successfully",
  "data": {
    "userId": "CVM2500001",
    "attachments": [
      {
        "filename": "photo-1702368509123-456789.jpg",
        "originalName": "photo.jpg",
        "path": "uploads/photo-1702368509123-456789.jpg",
        "mimetype": "image/jpeg",
        "size": 245678,
        "uploadedAt": "2025-12-12T07:28:29.123Z"
      },
      {
        "filename": "resume-1702368509456-789012.pdf",
        "originalName": "resume.pdf",
        "path": "uploads/resume-1702368509456-789012.pdf",
        "mimetype": "application/pdf",
        "size": 512345,
        "uploadedAt": "2025-12-12T07:28:29.456Z"
      }
    ],
    "totalAttachments": 3
  }
}
```

**Error Responses:**

*404 - Profile Not Found:*
```json
{
  "success": false,
  "message": "Profile not found"
}
```

*400 - No Files Uploaded:*
```json
{
  "success": false,
  "message": "No files uploaded"
}
```

*400 - Invalid File Type:*
```json
{
  "success": false,
  "message": "File type image/bmp is not supported. Please upload images, PDFs, or documents."
}
```

## Database Schema

The `attachments` field is an array of objects with the following structure:

```javascript
attachments: [{
  filename: String,        // Unique filename stored on server
  originalName: String,    // Original filename from user
  path: String,           // Full path to file
  mimetype: String,       // MIME type of file
  size: Number,           // File size in bytes
  uploadedAt: Date        // Upload timestamp
}]
```

## Accessing Uploaded Files

Uploaded files are served statically and can be accessed via:

```
http://localhost:5000/uploads/{filename}
```

Example:
```
http://localhost:5000/uploads/photo-1702368509123-456789.jpg
```

## File Storage

- Files are stored in the `uploads/` directory
- Filenames are automatically generated: `{originalname}-{timestamp}-{random}.{ext}`
- The uploads directory is created automatically if it doesn't exist
- The uploads directory is excluded from git via `.gitignore`

## Limits

- **Maximum files per request:** 10
- **Maximum file size:** 10MB per file
- **Total request size:** Limited by Express body parser (10MB)

## Security Considerations

1. **File Type Validation:** Only allowed MIME types are accepted
2. **File Size Limits:** Prevents large file uploads
3. **Unique Filenames:** Prevents file overwrites
4. **Path Traversal Protection:** Multer handles secure file paths

## Configuration

You can modify the upload settings in `middleware/upload.js`:

```javascript
const upload = multer({
  storage: storage,
  fileFilter: fileFilter,
  limits: {
    fileSize: 10 * 1024 * 1024, // Change file size limit
    files: 10                    // Change max number of files
  }
});
```

## Error Handling

All errors are handled by the global error handler and return appropriate HTTP status codes:
- 400: Bad request (no files, invalid file type)
- 404: Profile not found
- 500: Server error

## Testing

Test the upload functionality:

1. Create a matrimonial profile first
2. Note the returned `userId`
3. Use the upload endpoint with that `userId`
4. Verify files are stored in `uploads/` directory
5. Check database for attachment metadata
6. Access files via the static URL

## Future Enhancements

Potential improvements:
- [ ] Cloud storage integration (AWS S3, Google Cloud Storage)
- [ ] Image compression and resizing
- [ ] Virus scanning
- [ ] File deletion endpoint
- [ ] Download all attachments as ZIP
- [ ] Thumbnail generation for images
