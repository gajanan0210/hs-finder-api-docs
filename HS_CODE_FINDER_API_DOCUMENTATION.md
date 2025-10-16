# HS Code Finder API Documentation - helpfull for skip middle steps that not need to show

## Overview

The HS Code Finder is a comprehensive AI-powered system for classifying products according to Harmonized System (HS) codes. It provides a complete workflow from product identification to precise HS code classification with confidence scoring and detailed rationale.

## Table of Contents

1. [System Architecture](#system-architecture)
2. [API Endpoints](#api-endpoints)
3. [Request/Response Formats](#requestresponse-formats)
4. [Conversation States](#conversation-states)
5. [Implementation Guide](#implementation-guide)
6. [Frontend Integration](#frontend-integration)
7. [Error Handling](#error-handling)
8. [Configuration](#configuration)
9. [Examples](#examples)

---

## System Architecture

### Core Components

1. **Express.js Server** - Main API server
2. **OpenAI Service** - AI-powered classification
3. **Product Service** - External product data retrieval
4. **Datasheet Service** - Document processing
5. **Conversation Manager** - Session state management
6. **HS Classification Service** - Final precise classification

### External Dependencies

- **Product API**: `http://194.238.16.84:6006/product`
- **Datasheet Extraction API**: `http://194.238.16.84:9091/extract-datasheet`
- **HS Codes API**: `http://194.238.16.84:6001/hscodes`
- **OpenAI API**: GPT-4 for classification analysis

---

## API Endpoints

### Base URL
```
http://localhost:8000
```

### 1. Health Check

**Endpoint:** `GET /health`

**Description:** Check if the API server is running

**Response:**
```json
{
  "status": "OK",
  "message": "HS Code Finder API is running"
}
```

### 2. Chat Message

**Endpoint:** `POST /api/chat/message`

**Description:** Main conversation endpoint for HS code classification

**Request Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "message": "string",
  "sessionId": "string"
}
```

**Response:**
```json
{
  "success": boolean,
  "data": {
    "message": "string",
    "sessionId": "string",
    "conversationState": "string",
    "options": array | null,
    "requiresFile": boolean,
    "structuredData": object | null
  }
}
```

### 3. File Upload

**Endpoint:** `POST /api/chat/upload-datasheet`

**Description:** Upload product datasheet for analysis

**Request Headers:**
```
Content-Type: multipart/form-data
```

**Request Body:**
```
file: File (PDF, DOC, DOCX, TXT, JPG, PNG - max 10MB)
sessionId: string
```

**Response:**
```json
{
  "success": boolean,
  "data": {
    "message": "string",
    "sessionId": "string",
    "conversationState": "string",
    "structuredData": object | null
  }
}
```

### 4. Get Conversation

**Endpoint:** `GET /api/chat/conversation/:sessionId`

**Description:** Retrieve conversation history

**Response:**
```json
{
  "success": boolean,
  "data": {
    "sessionId": "string",
    "messages": array,
    "state": "string",
    "createdAt": "string"
  }
}
```

### 5. Reset Conversation

**Endpoint:** `DELETE /api/chat/conversation/:sessionId`

**Description:** Reset conversation state

**Response:**
```json
{
  "success": boolean,
  "message": "string"
}
```

---

## Request/Response Formats

### Message Request Format

```json
{
  "message": "Find HS code for laptop computers",
  "sessionId": "xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx"
}
```

### Structured Data Response Format

```json
{
  "topCode": {
    "code": "8471.30",
    "description": "Portable automatic data processing machines...",
    "confidence": 95
  },
  "alternativeCodes": [
    {
      "code": "8470.90",
      "description": "Other calculating machines...",
      "confidence": 25
    }
  ],
  "whyThisCode": {
    "exactCodeDescription": "Detailed explanation...",
    "keywords": ["portable", "≤10 kg", "CPU", "keyboard", "display"]
  },
  "featureExtraction": [
    {
      "label": "Processing architecture",
      "description": "Integrated central processing unit..."
    }
  ],
  "exclusions": [
    {
      "code": "8470",
      "description": "Calculating machines excluded because..."
    }
  ],
  "decisionLogic": {
    "confidenceScore": 93,
    "factors": [
      {
        "factor": "Meets portable ADP criteria",
        "weight": 45
      }
    ]
  },
  "finalHSCode": {
    "code": "84713010",
    "description": "Personal computer",
    "confidenceScore": 95,
    "reasoning": "Most specific classification..."
  }
}
```

---

## Conversation States

The system uses a state machine to manage the conversation flow:

### State Flow Diagram

```
initial → awaiting_country → product_confirmation → hs4_completed → wco_analysis_completed → classification_completed
                                     ↓
                              awaiting_file_upload → hs4_completed → ...
```

### State Descriptions

| State | Description | Expected User Input |
|-------|-------------|-------------------|
| `initial` | Starting state | Product query |
| `awaiting_country` | Waiting for country selection | Country name |
| `product_confirmation` | Confirming product details | "yes" or "no" |
| `awaiting_file_upload` | Waiting for datasheet upload | File upload |
| `hs4_completed` | HS4 classification done | Auto-continues |
| `wco_analysis_completed` | WCO analysis done | Auto-continues |
| `classification_completed` | Final classification ready | N/A |

---

## Implementation Guide

### 1. Server Setup

#### Prerequisites
```bash
Node.js >= 14.x
npm or yarn
```

#### Installation
```bash
npm install express cors dotenv multer
```

#### Environment Variables (.env)
```env
PORT=8000
OPENAI_API_KEY=your_openai_api_key
PRODUCT_API_URL=http://194.238.16.84:6006/product
DATASHEET_EXTRACTION_API_URL=http://194.238.16.84:9091/extract-datasheet
NODE_ENV=development
```

#### Basic Server Structure
```javascript
const express = require('express');
const cors = require('cors');
const dotenv = require('dotenv');

dotenv.config();

const app = express();
const PORT = process.env.PORT || 8000;

// Middleware
app.use(cors());
app.use(express.json({ limit: '50mb' }));
app.use(express.urlencoded({ extended: true, limit: '50mb' }));

// Routes
app.use('/api/chat', require('./routes/chat'));

// Health check
app.get('/health', (req, res) => {
  res.json({ status: 'OK', message: 'HS Code Finder API is running' });
});

app.listen(PORT, () => {
  console.log(`🚀 HS Code Finder API running on http://localhost:${PORT}`);
});
```

### 2. Route Implementation

#### Chat Routes (routes/chat.js)
```javascript
const express = require('express');
const multer = require('multer');
const { ChatController } = require('../controllers/chatController');

const router = express.Router();

// Configure multer for file uploads
const upload = multer({
  storage: multer.memoryStorage(),
  limits: { fileSize: 10 * 1024 * 1024 }, // 10MB
  fileFilter: (req, file, cb) => {
    const allowedTypes = [
      'application/pdf',
      'application/msword',
      'application/vnd.openxmlformats-officedocument.wordprocessingml.document',
      'text/plain',
      'image/jpeg',
      'image/png'
    ];
    cb(null, allowedTypes.includes(file.mimetype));
  }
});

const chatController = new ChatController();

// Main endpoints
router.post('/message', chatController.handleMessage.bind(chatController));
router.post('/upload-datasheet', upload.single('file'), chatController.handleDatasheetUpload.bind(chatController));
router.get('/conversation/:sessionId', chatController.getConversation.bind(chatController));
router.delete('/conversation/:sessionId', chatController.resetConversation.bind(chatController));

module.exports = router;
```

### 3. Controller Implementation

#### Chat Controller Structure
```javascript
class ChatController {
  constructor() {
    this.openaiService = new OpenAIService();
    this.productService = new ProductService();
    this.datasheetService = new DatasheetService();
    this.conversationManager = new ConversationManager();
    this.hsClassificationService = new HSClassificationService();
  }

  async handleMessage(req, res) {
    try {
      const { message, sessionId } = req.body;
      
      // Validation
      if (!message || !sessionId) {
        return res.status(400).json({
          success: false,
          error: 'Message and sessionId are required'
        });
      }

      // Get or create conversation
      let conversation = this.conversationManager.getConversation(sessionId);
      if (!conversation) {
        conversation = this.conversationManager.createConversation(sessionId);
      }

      // Process message based on state
      const response = await this.processMessage(message, conversation);
      
      // Build API response
      const apiResponse = {
        success: true,
        data: {
          message: response.message,
          sessionId: sessionId,
          conversationState: conversation.state,
          options: response.options || null,
          requiresFile: response.requiresFile || false
        }
      };

      // Add structured data if classification completed
      if (conversation.state === 'classification_completed') {
        const structuredData = await this.openaiService.generateStructuredUIData(conversation);
        if (structuredData) {
          apiResponse.data.structuredData = structuredData;
        }
      }

      res.json(apiResponse);
    } catch (error) {
      console.error('Error in handleMessage:', error);
      res.status(500).json({
        success: false,
        error: 'Internal server error'
      });
    }
  }
}
```

---

## Frontend Integration

### 1. HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HS Code Finder</title>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🎯 HS Code Finder</h1>
        </div>
        
        <div id="status" class="status">🔴 Connecting...</div>
        
        <div id="chatContainer" class="chat-container">
            <!-- Messages will be added here -->
        </div>
        
        <div id="finalResultContainer" class="final-result-container">
            <!-- Final results will be displayed here -->
        </div>
        
        <div id="fileUpload" class="file-upload">
            <input type="file" id="fileInput" accept=".pdf,.doc,.docx,.txt,.jpg,.jpeg,.png">
            <button onclick="uploadFile()">Upload File</button>
        </div>
        
        <div class="input-area">
            <textarea id="messageInput" placeholder="Type your message..."></textarea>
            <button id="sendButton" onclick="sendMessage()">Send</button>
        </div>
    </div>
</body>
</html>
```

### 2. JavaScript Implementation

#### Configuration
```javascript
const API_BASE_URL = 'http://localhost:8000';
let sessionId = generateSessionId();
let isConnected = false;
let conversationState = 'initial';
let currentJsonData = null;
```

#### Core Functions
```javascript
// Generate unique session ID
function generateSessionId() {
    return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, function(c) {
        const r = Math.random() * 16 | 0;
        const v = c == 'x' ? r : (r & 0x3 | 0x8);
        return v.toString(16);
    });
}

// Check server connection
async function checkConnection() {
    try {
        const response = await fetch(`${API_BASE_URL}/health`);
        if (response.ok) {
            updateStatus('connected', '🟢 Connected to server');
            isConnected = true;
        }
    } catch (error) {
        updateStatus('disconnected', '🔴 Server unavailable');
        isConnected = false;
        setTimeout(checkConnection, 5000);
    }
}

// Send message to API
async function sendMessage() {
    const messageInput = document.getElementById('messageInput');
    const message = messageInput.value.trim();
    
    if (!message || !isConnected) return;
    
    try {
        const response = await fetch(`${API_BASE_URL}/api/chat/message`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ message, sessionId })
        });
        
        const data = await response.json();
        
        if (data.success) {
            handleResponse(data);
        }
    } catch (error) {
        console.error('Error:', error);
        addMessage('Error occurred. Please try again.');
    }
}

// Handle API response
function handleResponse(data) {
    // Update conversation state
    if (data.data.conversationState) {
        conversationState = data.data.conversationState;
    }
    
    // Handle different states
    switch (conversationState) {
        case 'awaiting_file_upload':
            showFileUpload();
            break;
        case 'hs4_completed':
            continueToHS6();
            break;
        case 'wco_analysis_completed':
            autoConfirmHS6();
            break;
        case 'classification_completed':
            displayFinalResult(data.data.structuredData);
            break;
        default:
            addMessage(data.data.message);
    }
}
```

#### File Upload Implementation
```javascript
async function uploadFile() {
    const fileInput = document.getElementById('fileInput');
    const file = fileInput.files[0];
    
    if (!file) return;
    
    const formData = new FormData();
    formData.append('file', file);
    formData.append('sessionId', sessionId);
    
    try {
        const response = await fetch(`${API_BASE_URL}/api/chat/upload-datasheet`, {
            method: 'POST',
            body: formData
        });
        
        const data = await response.json();
        
        if (data.success) {
            addMessage(`📎 File uploaded: ${file.name}`);
            handleResponse(data);
        }
    } catch (error) {
        console.error('Upload error:', error);
        addMessage('Upload failed. Please try again.');
    }
}
```

---

## Error Handling

### Server-Side Error Handling

```javascript
// Error handling middleware
const errorHandler = (err, req, res, next) => {
    console.error('Error:', err);
    
    if (err.name === 'ValidationError') {
        return res.status(400).json({
            success: false,
            error: 'Validation error',
            details: err.message
        });
    }
    
    if (err.name === 'MulterError') {
        return res.status(400).json({
            success: false,
            error: 'File upload error',
            details: err.message
        });
    }
    
    res.status(500).json({
        success: false,
        error: 'Internal server error'
    });
};
```

### Client-Side Error Handling

```javascript
// Global error handler
window.addEventListener('unhandledrejection', event => {
    console.error('Unhandled promise rejection:', event.reason);
    addMessage('An unexpected error occurred. Please refresh and try again.');
});

// API call with error handling
async function apiCall(url, options) {
    try {
        const response = await fetch(url, options);
        
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}: ${response.statusText}`);
        }
        
        return await response.json();
    } catch (error) {
        if (error.name === 'TypeError' && error.message.includes('fetch')) {
            throw new Error('Network error. Please check your connection.');
        }
        throw error;
    }
}
```

---

## Configuration

### Environment Variables

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `PORT` | Server port | No | 8000 |
| `OPENAI_API_KEY` | OpenAI API key | Yes | - |
| `PRODUCT_API_URL` | Product data API URL | Yes | - |
| `DATASHEET_EXTRACTION_API_URL` | Datasheet processing API URL | Yes | - |
| `NODE_ENV` | Environment mode | No | development |

### API Configuration

```javascript
// config/api.js
module.exports = {
    openai: {
        apiKey: process.env.OPENAI_API_KEY,
        model: 'gpt-4',
        maxTokens: 4000,
        temperature: 0.1
    },
    external: {
        productApi: process.env.PRODUCT_API_URL,
        datasheetApi: process.env.DATASHEET_EXTRACTION_API_URL,
        hsCodesApi: 'http://194.238.16.84:6001/hscodes'
    },
    upload: {
        maxFileSize: 10 * 1024 * 1024, // 10MB
        allowedTypes: [
            'application/pdf',
            'application/msword',
            'application/vnd.openxmlformats-officedocument.wordprocessingml.document',
            'text/plain',
            'image/jpeg',
            'image/png'
        ]
    }
};
```

---

## Examples

### 1. Basic Product Query

**Request:**
```bash
curl -X POST http://localhost:8000/api/chat/message \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Find HS code for laptop computers",
    "sessionId": "test-session-123"
  }'
```

**Response:**
```json
{
  "success": true,
  "data": {
    "message": "I found the product \"laptop computers\" but I need to know the country. Please select a country or type the country name:",
    "sessionId": "test-session-123",
    "conversationState": "awaiting_country",
    "options": null,
    "requiresFile": false
  }
}
```

### 2. Country Selection

**Request:**
```bash
curl -X POST http://localhost:8000/api/chat/message \
  -H "Content-Type: application/json" \
  -d '{
    "message": "india",
    "sessionId": "test-session-123"
  }'
```

**Response:**
```json
{
  "success": true,
  "data": {
    "message": "✅ **Found Product Information**\n\n**Product Name:** laptop computers\n**Country:** India\n\n**📋 Specifications:** Portable digital automatic data processing machines...\n\n**Is this the product you're looking for?**",
    "sessionId": "test-session-123",
    "conversationState": "product_confirmation",
    "options": null,
    "requiresFile": false
  }
}
```

### 3. Product Confirmation

**Request:**
```bash
curl -X POST http://localhost:8000/api/chat/message \
  -H "Content-Type: application/json" \
  -d '{
    "message": "yes",
    "sessionId": "test-session-123"
  }'
```

**Response:**
```json
{
  "success": true,
  "data": {
    "message": "Perfect! ✅ Now I'll analyze this product for HS code classification.",
    "sessionId": "test-session-123",
    "conversationState": "hs4_completed",
    "options": null,
    "requiresFile": false
  }
}
```

### 4. File Upload Example

**Request:**
```bash
curl -X POST http://localhost:8000/api/chat/upload-datasheet \
  -F "file=@product-datasheet.pdf" \
  -F "sessionId=test-session-123"
```

**Response:**
```json
{
  "success": true,
  "data": {
    "message": "📎 File uploaded and processed successfully. Continuing with classification...",
    "sessionId": "test-session-123",
    "conversationState": "hs4_completed"
  }
}
```

### 5. Final Classification Result

**Response with Structured Data:**
```json
{
  "success": true,
  "data": {
    "message": "🎉 **Final Classification Complete!**",
    "sessionId": "test-session-123",
    "conversationState": "classification_completed",
    "structuredData": {
      "topCode": {
        "code": "8471.30",
        "description": "Portable automatic data processing machines...",
        "confidence": 95
      },
      "finalHSCode": {
        "code": "84713010",
        "description": "Personal computer",
        "confidenceScore": 98,
        "reasoning": "Most specific classification for laptop computers"
      },
      "featureExtraction": [
        {
          "label": "Form Factor & Weight",
          "description": "Portable laptop/notebook design with total weight not exceeding 10 kg"
        }
      ],
      "decisionLogic": {
        "confidenceScore": 93,
        "factors": [
          {
            "factor": "Meets portable ADP criteria",
            "weight": 45
          }
        ]
      }
    }
  }
}
```

---

## Testing

### Unit Tests Example

```javascript
// tests/api.test.js
const request = require('supertest');
const app = require('../server');

describe('HS Code Finder API', () => {
  test('Health check should return OK', async () => {
    const response = await request(app).get('/health');
    expect(response.status).toBe(200);
    expect(response.body.status).toBe('OK');
  });

  test('Chat message should require sessionId', async () => {
    const response = await request(app)
      .post('/api/chat/message')
      .send({ message: 'test' });
    
    expect(response.status).toBe(400);
    expect(response.body.success).toBe(false);
  });

  test('Valid chat message should return success', async () => {
    const response = await request(app)
      .post('/api/chat/message')
      .send({
        message: 'Find HS code for laptop',
        sessionId: 'test-session'
      });
    
    expect(response.status).toBe(200);
    expect(response.body.success).toBe(true);
  });
});
```

### Integration Testing

```javascript
// tests/integration.test.js
describe('Full Classification Flow', () => {
  let sessionId;

  beforeEach(() => {
    sessionId = `test-${Date.now()}`;
  });

  test('Complete laptop classification flow', async () => {
    // Step 1: Initial query
    let response = await request(app)
      .post('/api/chat/message')
      .send({
        message: 'Find HS code for laptop computers',
        sessionId
      });
    
    expect(response.body.data.conversationState).toBe('awaiting_country');

    // Step 2: Country selection
    response = await request(app)
      .post('/api/chat/message')
      .send({
        message: 'india',
        sessionId
      });
    
    expect(response.body.data.conversationState).toBe('product_confirmation');

    // Step 3: Product confirmation
    response = await request(app)
      .post('/api/chat/message')
      .send({
        message: 'yes',
        sessionId
      });
    
    // Continue through the flow...
    expect(response.body.success).toBe(true);
  });
});
```

---

## Deployment

### Docker Configuration

```dockerfile
# Dockerfile
FROM node:16-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 8000

CMD ["node", "server.js"]
```

### Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  hs-code-finder:
    build: .
    ports:
      - "8000:8000"
    environment:
      - NODE_ENV=production
      - PORT=8000
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - PRODUCT_API_URL=${PRODUCT_API_URL}
      - DATASHEET_EXTRACTION_API_URL=${DATASHEET_EXTRACTION_API_URL}
    restart: unless-stopped
```

### Production Deployment

```bash
# Build and deploy
docker-compose up -d

# Check logs
docker-compose logs -f

# Scale if needed
docker-compose up -d --scale hs-code-finder=3
```

---

## Security Considerations

### 1. Input Validation

```javascript
const { body, validationResult } = require('express-validator');

// Validation middleware
const validateMessage = [
  body('message').isLength({ min: 1, max: 1000 }).trim().escape(),
  body('sessionId').isUUID(),
  (req, res, next) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({
        success: false,
        error: 'Validation failed',
        details: errors.array()
      });
    }
    next();
  }
];
```

### 2. Rate Limiting

```javascript
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // limit each IP to 100 requests per windowMs
  message: {
    success: false,
    error: 'Too many requests, please try again later.'
  }
});

app.use('/api/', limiter);
```

### 3. File Upload Security

```javascript
const fileFilter = (req, file, cb) => {
  // Check file type
  const allowedTypes = ['application/pdf', 'text/plain'];
  if (!allowedTypes.includes(file.mimetype)) {
    return cb(new Error('Invalid file type'), false);
  }
  
  // Check file size
  if (file.size > 10 * 1024 * 1024) {
    return cb(new Error('File too large'), false);
  }
  
  cb(null, true);
};
```

---

## Monitoring and Logging

### Logging Configuration

```javascript
const winston = require('winston');

const logger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' }),
    new winston.transports.Console({
      format: winston.format.simple()
    })
  ]
});
```

### Health Monitoring

```javascript
// Health check with detailed status
app.get('/health', (req, res) => {
  const health = {
    status: 'OK',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    memory: process.memoryUsage(),
    version: process.env.npm_package_version || '1.0.0'
  };
  
  res.json(health);
});
```

---

## Troubleshooting

### Common Issues

1. **Connection Refused**
   - Check if server is running on correct port
   - Verify firewall settings
   - Check environment variables

2. **OpenAI API Errors**
   - Verify API key is valid
   - Check rate limits
   - Monitor token usage

3. **File Upload Failures**
   - Check file size limits
   - Verify file type restrictions
   - Check disk space

4. **State Management Issues**
   - Clear browser cache
   - Reset conversation state
   - Check session ID generation

### Debug Mode

```javascript
// Enable debug logging
if (process.env.NODE_ENV === 'development') {
  app.use((req, res, next) => {
    console.log(`${req.method} ${req.path}`, req.body);
    next();
  });
}
```

---

## Support and Maintenance

### API Versioning

```javascript
// Version 1 routes
app.use('/api/v1/chat', chatRoutesV1);

// Version 2 routes (future)
app.use('/api/v2/chat', chatRoutesV2);
```

### Backup and Recovery

```javascript
// Conversation backup
const backupConversations = () => {
  const conversations = conversationManager.getAllConversations();
  fs.writeFileSync(
    `backup-${Date.now()}.json`,
    JSON.stringify(conversations, null, 2)
  );
};

// Schedule daily backups
setInterval(backupConversations, 24 * 60 * 60 * 1000);
```

---

This documentation provides a complete guide for implementing and maintaining the HS Code Finder API system. For additional support or questions, please refer to the troubleshooting section or contact the development team.
