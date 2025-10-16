# HS Code Classification Chatbot - Complete API Documentation

## 🚀 Quick Start Guide

**Base URL:** `http://localhost:3000/api`

**Test the API:**
```bash
curl -X POST http://localhost:3000/api/chat/message \
  -H "Content-Type: application/json" \
  -d '{"message": "steel pipes", "sessionId": "test-123"}'
```

---

## Table of Contents
1. [System Overview](#system-overview)
2. [API Endpoints](#api-endpoints)
3. [Integration Guide](#integration-guide)
4. [Conversation Flow](#conversation-flow)
5. [Data Structures](#data-structures)
6. [Error Handling](#error-handling)
7. [File Upload](#file-upload)
8. [Examples](#examples)
9. [Configuration](#configuration)

---

## System Overview

The HS Code Classification Chatbot is an AI-powered conversational system that helps classify products for international trade using Harmonized System (HS) codes.

### 🎯 Key Features
- **Conversational Interface**: Natural chat-based interaction
- **AI-Powered Classification**: Uses OpenAI GPT-5 for intelligent analysis
- **Multi-Step Process**: HS4 → WCO Analysis → HS6 → Final Precise Codes
- **Document Processing**: Extract specifications from datasheets (PDF, DOC, DOCX, TXT, JPG, PNG)
- **Country-Specific Results**: Get precise codes for specific countries
- **Session Management**: Maintains conversation context and state
- **Structured Output**: Returns both human-readable and structured data

### 🔄 Classification Workflow
```
User Input → Product Extraction → Country Selection → Product Confirmation → 
HS4 Classification → WCO Analysis → Final Classification → Structured Results
```

---

## API Endpoints

### Base URL
```
http://localhost:3000/api
```

### 1. 💬 Main Chat Endpoint

#### POST `/chat/message`
**Primary endpoint for all chat interactions**

**Request:**
```json
{
  "message": "string (required)",
  "sessionId": "string (required)"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "message": "string",
    "sessionId": "string", 
    "conversationState": "string",
    "options": ["string"] (optional),
    "requiresFile": false,
    "structuredData": {} (when classification completed)
  }
}
```

**Example:**
```bash
curl -X POST http://localhost:3000/api/chat/message \
  -H "Content-Type: application/json" \
  -d '{
    "message": "steel pipes for construction",
    "sessionId": "user-123"
  }'
```

### 2. 📎 File Upload Endpoint

#### POST `/chat/upload-datasheet`
**Upload product datasheets for specification extraction**

**Request:**
- Content-Type: `multipart/form-data`
- File field: `file`
- Supported formats: PDF, DOC, DOCX, TXT, JPG, PNG
- Max size: 10MB

**Response:**
```json
{
  "success": true,
  "data": {
    "message": "string",
    "sessionId": "string",
    "conversationState": "string",
    "extractedProducts": [
      {
        "product_name": "string",
        "specifications": "string"
      }
    ]
  }
}
```

**Example:**
```bash
curl -X POST http://localhost:3000/api/chat/upload-datasheet \
  -F "file=@product-spec.pdf" \
  -F "sessionId=user-123"
```

### 3. 🔍 Direct HS Classification

#### POST `/chat/classify-hs`
**Direct classification without conversation flow**

**Request:**
```json
{
  "product": "string (required)",
  "country": "string (optional, default: China)",
  "specifications": "string (optional)"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "hs4Classifications": [
      {
        "hs4_code": "string",
        "description": "string", 
        "confidence_score": number,
        "explanation": "string"
      }
    ],
    "comprehensiveAnalysis": {
      "final_recommendation": {
        "best_hs6_code": "string",
        "confidence_score": number,
        "comprehensive_reasoning": "string"
      }
    },
    "finalPreciseCodes": {
      "recommended_codes": [
        {
          "code": "string",
          "description": "string",
          "confidence_score": number
        }
      ]
    }
  }
}
```

### 4. 📋 Conversation Management

#### GET `/chat/conversation/{sessionId}`
**Get conversation history**

**Response:**
```json
{
  "success": true,
  "data": {
    "sessionId": "string",
    "state": "string",
    "messages": [
      {
        "role": "user|assistant",
        "content": "string",
        "timestamp": "ISO date"
      }
    ],
    "data": {}
  }
}
```

#### DELETE `/chat/conversation/{sessionId}`
**Reset conversation**

**Response:**
```json
{
  "success": true,
  "message": "Conversation reset successfully"
}
```

### 5. ❤️ Health Check

#### GET `/health`
**Check API status**

**Response:**
```json
{
  "status": "OK",
  "message": "HS Code Finder API is running"
}
```

---

## Integration Guide

### 🚀 Quick Integration (5 minutes)

#### Step 1: Initialize Chat
```javascript
const API_BASE = 'http://localhost:3000/api';
const sessionId = 'user-' + Date.now(); // Generate unique session ID

async function startChat(message) {
  const response = await fetch(`${API_BASE}/chat/message`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ message, sessionId })
  });
  
  return response.json();
}

// Start classification
const result = await startChat("steel pipes for construction");
console.log(result.data.message); // Bot response
```

#### Step 2: Handle Conversation Flow
```javascript
async function handleUserInput(userMessage) {
  const response = await fetch(`${API_BASE}/chat/message`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ 
      message: userMessage, 
      sessionId: sessionId 
    })
  });
  
  const result = await response.json();
  
  if (result.success) {
    const { message, options, requiresFile, structuredData } = result.data;
    
    // Display bot message
    displayMessage(message);
    
    // Show options if available
    if (options) {
      showOptions(options);
    }
    
    // Show file upload if required
    if (requiresFile) {
      showFileUpload();
    }
    
    // Handle final results
    if (structuredData) {
      displayResults(structuredData);
    }
  }
}
```

#### Step 3: Handle File Upload
```javascript
async function uploadFile(file) {
  const formData = new FormData();
  formData.append('file', file);
  formData.append('sessionId', sessionId);
  
  const response = await fetch(`${API_BASE}/chat/upload-datasheet`, {
    method: 'POST',
    body: formData
  });
  
  return response.json();
}
```

### 🎯 Complete Integration Example

```html
<!DOCTYPE html>
<html>
<head>
    <title>HS Code Classifier</title>
    <style>
        .chat-container { max-width: 600px; margin: 0 auto; padding: 20px; }
        .message { margin: 10px 0; padding: 10px; border-radius: 5px; }
        .user-message { background: #e3f2fd; text-align: right; }
        .bot-message { background: #f5f5f5; }
        .options { margin: 10px 0; }
        .option-btn { margin: 5px; padding: 8px 16px; cursor: pointer; }
        .results { background: #e8f5e8; padding: 15px; margin: 10px 0; }
    </style>
</head>
<body>
    <div class="chat-container">
        <div id="messages"></div>
        <div id="options"></div>
        <div id="file-upload" style="display:none;">
            <input type="file" id="fileInput" accept=".pdf,.doc,.docx,.txt,.jpg,.png">
            <button onclick="uploadFile()">Upload</button>
        </div>
        <div>
            <input type="text" id="messageInput" placeholder="Type your message...">
            <button onclick="sendMessage()">Send</button>
        </div>
        <div id="results"></div>
    </div>

    <script>
        const API_BASE = 'http://localhost:3000/api';
        const sessionId = 'user-' + Date.now();

        async function sendMessage() {
            const input = document.getElementById('messageInput');
            const message = input.value.trim();
            if (!message) return;

            // Display user message
            addMessage(message, 'user');
            input.value = '';

            try {
                const response = await fetch(`${API_BASE}/chat/message`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ message, sessionId })
                });

                const result = await response.json();
                
                if (result.success) {
                    const { message: botMessage, options, requiresFile, structuredData } = result.data;
                    
                    // Display bot message
                    addMessage(botMessage, 'bot');
                    
                    // Show options
                    showOptions(options);
                    
                    // Show file upload
                    document.getElementById('file-upload').style.display = requiresFile ? 'block' : 'none';
                    
                    // Show results
                    if (structuredData) {
                        showResults(structuredData);
                    }
                } else {
                    addMessage('Error: ' + result.error, 'bot');
                }
            } catch (error) {
                addMessage('Network error: ' + error.message, 'bot');
            }
        }

        function addMessage(text, sender) {
            const messagesDiv = document.getElementById('messages');
            const messageDiv = document.createElement('div');
            messageDiv.className = `message ${sender}-message`;
            messageDiv.innerHTML = text.replace(/\n/g, '<br>');
            messagesDiv.appendChild(messageDiv);
            messagesDiv.scrollTop = messagesDiv.scrollHeight;
        }

        function showOptions(options) {
            const optionsDiv = document.getElementById('options');
            optionsDiv.innerHTML = '';
            
            if (options && options.length > 0) {
                options.forEach(option => {
                    const btn = document.createElement('button');
                    btn.className = 'option-btn';
                    btn.textContent = option;
                    btn.onclick = () => {
                        document.getElementById('messageInput').value = option;
                        sendMessage();
                    };
                    optionsDiv.appendChild(btn);
                });
            }
        }

        async function uploadFile() {
            const fileInput = document.getElementById('fileInput');
            const file = fileInput.files[0];
            if (!file) return;

            const formData = new FormData();
            formData.append('file', file);
            formData.append('sessionId', sessionId);

            try {
                const response = await fetch(`${API_BASE}/chat/upload-datasheet`, {
                    method: 'POST',
                    body: formData
                });

                const result = await response.json();
                
                if (result.success) {
                    addMessage(result.data.message, 'bot');
                    showOptions(result.data.options);
                } else {
                    addMessage('Upload error: ' + result.error, 'bot');
                }
            } catch (error) {
                addMessage('Upload failed: ' + error.message, 'bot');
            }
        }

        function showResults(structuredData) {
            const resultsDiv = document.getElementById('results');
            resultsDiv.innerHTML = '<h3>Classification Results:</h3>' + 
                                   '<pre>' + JSON.stringify(structuredData, null, 2) + '</pre>';
        }

        // Allow Enter key to send message
        document.getElementById('messageInput').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                sendMessage();
            }
        });

        // Start with welcome message
        window.onload = () => {
            addMessage('Welcome! I can help you classify products for HS codes. What product would you like to classify?', 'bot');
        };
    </script>
</body>
</html>
```

---

## Conversation Flow

### 🔄 State Machine

The chatbot uses a state machine to manage conversation flow:

```
initial → awaiting_country → product_confirmation → hs4_completed → 
wco_analysis_completed → final_classification_processing → classification_completed
```

### 📊 Conversation States

| State | Description | User Actions | Bot Response |
|-------|-------------|--------------|--------------|
| `initial` | Starting state | Provide product name | Ask for country |
| `awaiting_country` | Need country selection | Select/type country | Fetch product details |
| `product_confirmation` | Confirm product details | Yes/No confirmation | Proceed or retry |
| `hs4_completed` | HS4 classification done | Continue or stop | Show HS4 results |
| `wco_analysis_completed` | WCO analysis done | Get final codes | Show WCO results |
| `classification_completed` | Process finished | Start new | Show final results |

### 📎 File Upload States

| State | Description | User Actions | Bot Response |
|-------|-------------|--------------|--------------|
| `awaiting_file_upload` | Need file upload | Upload file | Process datasheet |
| `product_selection` | Multiple products found | Select product | Continue with selected |
| `datasheet_hs4_completed` | Datasheet HS4 done | Continue | Show HS4 results |

### 🎯 State Handling Example

```javascript
function handleBotResponse(response) {
  const { conversationState, message, options, requiresFile, structuredData } = response.data;
  
  switch (conversationState) {
    case 'initial':
      // Show welcome message and input field
      showMessage(message);
      showTextInput();
      break;
      
    case 'awaiting_country':
      // Show country selection options
      showMessage(message);
      showOptions(options);
      break;
      
    case 'product_confirmation':
      // Show product details and confirmation buttons
      showMessage(message);
      showOptions(['Yes, this is correct', 'No, this is not correct']);
      break;
      
    case 'awaiting_file_upload':
      // Show file upload interface
      showMessage(message);
      showFileUpload();
      break;
      
    case 'classification_completed':
      // Show final results
      showMessage(message);
      displayFinalResults(structuredData);
      showOptions(['Start new classification']);
      break;
      
    default:
      // Default handling
      showMessage(message);
      if (options) showOptions(options);
      if (requiresFile) showFileUpload();
  }
}
```

---

## Data Structures

### 📝 API Response Structure

```typescript
interface ApiResponse {
  success: boolean;
  data: {
    message: string;
    sessionId: string;
    conversationState: string;
    options?: string[];
    requiresFile?: boolean;
    structuredData?: StructuredData;
  };
  error?: {
    code: string;
    message: string;
  };
}
```

### 🎯 Structured Data (Final Results)

```typescript
interface StructuredData {
  classification_summary: {
    product_name: string;
    country: string;
    classification_date: string;
    total_processing_time: string;
  };
  
  hs4_analysis: {
    top_hs4_codes: Array<{
      hs4_code: string;
      description: string;
      confidence_score: number;
      explanation: string;
    }>;
    analysis_method: string;
  };
  
  wco_analysis: {
    final_recommendation: {
      best_hs6_code: string;
      confidence_score: number;
      comprehensive_reasoning: string;
    };
    documents_analyzed: number;
    processing_time: string;
  };
  
  final_precise_codes: {
    recommended_codes: Array<{
      code: string;
      description: string;
      confidence_score: number;
      reasoning: string;
    }>;
    total_codes_analyzed: number;
  };
  
  recommendations: {
    primary_hs_code: string;
    alternative_codes: string[];
    confidence_level: string;
    notes: string;
  };
}
```

### 📋 Conversation Data

```typescript
interface ConversationData {
  sessionId: string;
  state: string;
  messages: Array<{
    role: 'user' | 'assistant';
    content: string;
    timestamp: Date;
  }>;
  data: {
    product?: string;
    country?: string;
    productDetails?: {
      product_name: string;
      country: string;
      specification: string;
    };
    hs4Classifications?: HS4Classification[];
    comprehensiveWCOResult?: WCOAnalysisResult;
    finalPreciseResult?: FinalPreciseResult;
  };
}
```

### 🔍 HS4 Classification

```typescript
interface HS4Classification {
  hs4_code: string;          // e.g., "8443"
  description: string;       // e.g., "Printing machinery"
  confidence_score: number;  // 0-100
  explanation: string;       // Why this code matches
}
```

### 📊 WCO Analysis Result

```typescript
interface WCOAnalysisResult {
  final_recommendation: {
    best_hs6_code: string;           // e.g., "844332"
    confidence_score: number;        // 0-100
    comprehensive_reasoning: string; // Detailed explanation
  };
  documents_analyzed: number;
  processing_time_seconds: number;
}
```

### 🎯 Final Precise Result

```typescript
interface FinalPreciseResult {
  recommended_codes: Array<{
    code: string;              // e.g., "84433210"
    description: string;       // Official description
    confidence_score: number;  // 0-100
    reasoning: string;         // Why this code fits
  }>;
  analysis_summary: string;
  total_codes_analyzed: number;
}
```

---

## File Upload

### 📎 Supported File Types

| Format | Extension | Max Size | Use Case |
|--------|-----------|----------|----------|
| PDF | `.pdf` | 10MB | Product datasheets, specifications |
| Word | `.doc`, `.docx` | 10MB | Product documentation |
| Text | `.txt` | 10MB | Simple specifications |
| Images | `.jpg`, `.png` | 10MB | Product photos, spec sheets |

### 🔧 Upload Implementation

#### Frontend Upload
```javascript
async function uploadDatasheet(file, sessionId) {
  // Validate file
  const maxSize = 10 * 1024 * 1024; // 10MB
  const allowedTypes = ['application/pdf', 'application/msword', 
    'application/vnd.openxmlformats-officedocument.wordprocessingml.document',
    'text/plain', 'image/jpeg', 'image/png'];
  
  if (file.size > maxSize) {
    throw new Error('File size exceeds 10MB limit');
  }
  
  if (!allowedTypes.includes(file.type)) {
    throw new Error('Unsupported file type');
  }
  
  // Upload file
  const formData = new FormData();
  formData.append('file', file);
  formData.append('sessionId', sessionId);
  
  const response = await fetch('/api/chat/upload-datasheet', {
    method: 'POST',
    body: formData
  });
  
  return response.json();
}
```

#### Upload with Progress
```javascript
function uploadWithProgress(file, sessionId, onProgress) {
  return new Promise((resolve, reject) => {
    const xhr = new XMLHttpRequest();
    const formData = new FormData();
    
    formData.append('file', file);
    formData.append('sessionId', sessionId);
    
    xhr.upload.addEventListener('progress', (e) => {
      if (e.lengthComputable) {
        const percentComplete = (e.loaded / e.total) * 100;
        onProgress(percentComplete);
      }
    });
    
    xhr.addEventListener('load', () => {
      if (xhr.status === 200) {
        resolve(JSON.parse(xhr.responseText));
      } else {
        reject(new Error('Upload failed'));
      }
    });
    
    xhr.addEventListener('error', () => reject(new Error('Upload error')));
    
    xhr.open('POST', '/api/chat/upload-datasheet');
    xhr.send(formData);
  });
}
```

### 📋 Upload Response Handling

```javascript
async function handleFileUpload(file) {
  try {
    showProgress('Uploading file...');
    
    const result = await uploadDatasheet(file, sessionId);
    
    if (result.success) {
      const { message, extractedProducts } = result.data;
      
      // Show extraction results
      displayMessage(message);
      
      // Handle multiple products
      if (extractedProducts && extractedProducts.length > 1) {
        showProductSelection(extractedProducts);
      } else if (extractedProducts && extractedProducts.length === 1) {
        // Continue with single product
        continueWithProduct(extractedProducts[0]);
      }
    } else {
      showError('Upload failed: ' + result.error);
    }
  } catch (error) {
    showError('Upload error: ' + error.message);
  } finally {
    hideProgress();
  }
}
```

---

## Error Handling

### 🚨 Error Response Format

```json
{
  "success": false,
  "error": "string"
}
```

### 📋 Common Error Scenarios

| Scenario | Error Message | Resolution |
|----------|---------------|------------|
| Missing required fields | "Message and sessionId are required" | Include both fields |
| Invalid file type | "Invalid file type. Please upload PDF, DOC, DOCX, TXT, or image files." | Use supported formats |
| File too large | "File size exceeds 10MB limit" | Reduce file size |
| OpenAI API failure | "Failed to process message" | Check API key, retry |
| Network timeout | "Request timeout" | Retry with exponential backoff |
| Invalid session | "Session not found" | Start new conversation |

### 🛠️ Error Handling Implementation

```javascript
class ChatbotClient {
  constructor(baseUrl, options = {}) {
    this.baseUrl = baseUrl;
    this.retryAttempts = options.retryAttempts || 3;
    this.retryDelay = options.retryDelay || 1000;
  }

  async sendMessage(message, sessionId, attempt = 1) {
    try {
      const response = await fetch(`${this.baseUrl}/chat/message`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ message, sessionId }),
        timeout: 30000 // 30 second timeout
      });

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}: ${response.statusText}`);
      }

      const result = await response.json();
      
      if (!result.success) {
        throw new Error(result.error || 'Unknown error');
      }

      return result;
      
    } catch (error) {
      console.error(`Attempt ${attempt} failed:`, error.message);
      
      // Retry logic
      if (attempt < this.retryAttempts && this.shouldRetry(error)) {
        const delay = this.retryDelay * Math.pow(2, attempt - 1); // Exponential backoff
        await this.sleep(delay);
        return this.sendMessage(message, sessionId, attempt + 1);
      }
      
      throw error;
    }
  }

  shouldRetry(error) {
    // Retry on network errors, timeouts, and 5xx server errors
    return error.message.includes('timeout') || 
           error.message.includes('network') ||
           error.message.includes('500') ||
           error.message.includes('502') ||
           error.message.includes('503');
  }

  sleep(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}

// Usage
const client = new ChatbotClient('http://localhost:3000/api');

try {
  const result = await client.sendMessage('steel pipes', 'user-123');
  console.log(result.data.message);
} catch (error) {
  console.error('Failed to send message:', error.message);
  // Handle error appropriately
}
```

### 🔧 Frontend Error Handling

```javascript
function handleError(error, context = '') {
  console.error(`Error in ${context}:`, error);
  
  let userMessage = 'An error occurred. Please try again.';
  
  if (error.message.includes('timeout')) {
    userMessage = 'Request timed out. Please check your connection and try again.';
  } else if (error.message.includes('network')) {
    userMessage = 'Network error. Please check your internet connection.';
  } else if (error.message.includes('File size')) {
    userMessage = 'File is too large. Please use a file smaller than 10MB.';
  } else if (error.message.includes('Invalid file type')) {
    userMessage = 'Unsupported file type. Please use PDF, DOC, DOCX, TXT, JPG, or PNG files.';
  }
  
  // Show error to user
  showErrorMessage(userMessage);
  
  // Log for debugging
  logError({
    error: error.message,
    context: context,
    timestamp: new Date().toISOString(),
    userAgent: navigator.userAgent
  });
}

function showErrorMessage(message) {
  const errorDiv = document.createElement('div');
  errorDiv.className = 'error-message';
  errorDiv.textContent = message;
  errorDiv.style.cssText = `
    background: #ffebee;
    color: #c62828;
    padding: 12px;
    border-radius: 4px;
    margin: 10px 0;
    border-left: 4px solid #c62828;
  `;
  
  document.getElementById('messages').appendChild(errorDiv);
  
  // Auto-remove after 5 seconds
  setTimeout(() => {
    if (errorDiv.parentNode) {
      errorDiv.parentNode.removeChild(errorDiv);
    }
  }, 5000);
}
```

---

## Examples

### 🚀 Example 1: Basic Product Classification

```javascript
// Complete conversation flow
async function classifyProduct() {
  const sessionId = 'user-' + Date.now();
  
  // Step 1: Start with product
  let response = await fetch('http://localhost:3000/api/chat/message', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      message: 'steel pipes for construction',
      sessionId: sessionId
    })
  });
  
  let result = await response.json();
  console.log('Bot:', result.data.message);
  // Bot asks for country
  
  // Step 2: Provide country
  response = await fetch('http://localhost:3000/api/chat/message', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      message: 'India',
      sessionId: sessionId
    })
  });
  
  result = await response.json();
  console.log('Bot:', result.data.message);
  // Bot shows product details and asks for confirmation
  
  // Step 3: Confirm product
  response = await fetch('http://localhost:3000/api/chat/message', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      message: 'Yes, this is correct',
      sessionId: sessionId
    })
  });
  
  result = await response.json();
  console.log('Bot:', result.data.message);
  // Bot shows HS4 classifications
  
  // Step 4: Get complete classification
  response = await fetch('http://localhost:3000/api/chat/message', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      message: 'Yes, get complete HS classification',
      sessionId: sessionId
    })
  });
  
  result = await response.json();
  console.log('Bot:', result.data.message);
  // Bot processes WCO analysis
  
  // Step 5: Get final codes
  response = await fetch('http://localhost:3000/api/chat/message', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      message: 'Yes, get final precise codes',
      sessionId: sessionId
    })
  });
  
  result = await response.json();
  console.log('Bot:', result.data.message);
  
  // Final results with structured data
  if (result.data.structuredData) {
    console.log('Final Classification:', result.data.structuredData);
  }
}
```

### 📎 Example 2: File Upload Classification

```javascript
async function classifyFromFile() {
  const sessionId = 'user-' + Date.now();
  
  // Step 1: Upload file
  const fileInput = document.getElementById('fileInput');
  const file = fileInput.files[0];
  
  const formData = new FormData();
  formData.append('file', file);
  formData.append('sessionId', sessionId);
  
  let response = await fetch('http://localhost:3000/api/chat/upload-datasheet', {
    method: 'POST',
    body: formData
  });
  
  let result = await response.json();
  console.log('Bot:', result.data.message);
  
  // If multiple products found, select one
  if (result.data.extractedProducts && result.data.extractedProducts.length > 1) {
    response = await fetch('http://localhost:3000/api/chat/message', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        message: '1', // Select first product
        sessionId: sessionId
      })
    });
    
    result = await response.json();
    console.log('Bot:', result.data.message);
  }
  
  // Continue with classification process...
  response = await fetch('http://localhost:3000/api/chat/message', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      message: 'Yes, get complete HS classification',
      sessionId: sessionId
    })
  });
  
  result = await response.json();
  console.log('Final Result:', result.data.structuredData);
}
```

### 🎯 Example 3: Direct Classification API

```javascript
async function directClassification() {
  const response = await fetch('http://localhost:3000/api/chat/classify-hs', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      product: 'Digital printing machine',
      country: 'United States',
      specifications: 'High-resolution digital printing machine with automatic paper feeding, network connectivity, and duplex printing capabilities.'
    })
  });
  
  const result = await response.json();
  
  if (result.success) {
    console.log('HS4 Classifications:', result.data.hs4Classifications);
    console.log('WCO Analysis:', result.data.comprehensiveAnalysis);
    console.log('Final Codes:', result.data.finalPreciseCodes);
  }
}
```

### 🔄 Example 4: React Integration

```jsx
import React, { useState, useEffect } from 'react';

const HSCodeChatbot = () => {
  const [messages, setMessages] = useState([]);
  const [input, setInput] = useState('');
  const [sessionId] = useState('user-' + Date.now());
  const [loading, setLoading] = useState(false);
  const [options, setOptions] = useState([]);
  const [requiresFile, setRequiresFile] = useState(false);
  const [results, setResults] = useState(null);

  const sendMessage = async (message) => {
    setLoading(true);
    
    // Add user message
    setMessages(prev => [...prev, { role: 'user', content: message }]);
    
    try {
      const response = await fetch('http://localhost:3000/api/chat/message', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ message, sessionId })
      });
      
      const result = await response.json();
      
      if (result.success) {
        const { message: botMessage, options: botOptions, requiresFile: needsFile, structuredData } = result.data;
        
        // Add bot message
        setMessages(prev => [...prev, { role: 'assistant', content: botMessage }]);
        
        // Update UI state
        setOptions(botOptions || []);
        setRequiresFile(needsFile || false);
        
        if (structuredData) {
          setResults(structuredData);
        }
      }
    } catch (error) {
      console.error('Error:', error);
      setMessages(prev => [...prev, { role: 'assistant', content: 'Sorry, an error occurred.' }]);
    } finally {
      setLoading(false);
    }
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    if (input.trim()) {
      sendMessage(input);
      setInput('');
    }
  };

  const handleFileUpload = async (file) => {
    setLoading(true);
    
    const formData = new FormData();
    formData.append('file', file);
    formData.append('sessionId', sessionId);
    
    try {
      const response = await fetch('http://localhost:3000/api/chat/upload-datasheet', {
        method: 'POST',
        body: formData
      });
      
      const result = await response.json();
      
      if (result.success) {
        setMessages(prev => [...prev, { role: 'assistant', content: result.data.message }]);
        setOptions(result.data.options || []);
        setRequiresFile(false);
      }
    } catch (error) {
      console.error('Upload error:', error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="chatbot-container">
      <div className="messages">
        {messages.map((msg, index) => (
          <div key={index} className={`message ${msg.role}`}>
            {msg.content}
          </div>
        ))}
        {loading && <div className="loading">Processing...</div>}
      </div>
      
      {options.length > 0 && (
        <div className="options">
          {options.map((option, index) => (
            <button key={index} onClick={() => sendMessage(option)}>
              {option}
            </button>
          ))}
        </div>
      )}
      
      {requiresFile && (
        <div className="file-upload">
          <input 
            type="file" 
            accept=".pdf,.doc,.docx,.txt,.jpg,.png"
            onChange={(e) => handleFileUpload(e.target.files[0])}
          />
        </div>
      )}
      
      <form onSubmit={handleSubmit}>
        <input
          type="text"
          value={input}
          onChange={(e) => setInput(e.target.value)}
          placeholder="Type your message..."
          disabled={loading}
        />
        <button type="submit" disabled={loading}>Send</button>
      </form>
      
      {results && (
        <div className="results">
          <h3>Classification Results</h3>
          <pre>{JSON.stringify(results, null, 2)}</pre>
        </div>
      )}
    </div>
  );
};

export default HSCodeChatbot;
```

### 📱 Example 5: Mobile-Friendly Implementation

```javascript
class MobileChatbot {
  constructor(containerId, apiUrl) {
    this.container = document.getElementById(containerId);
    this.apiUrl = apiUrl;
    this.sessionId = 'mobile-' + Date.now();
    this.init();
  }

  init() {
    this.container.innerHTML = `
      <div class="mobile-chat">
        <div class="chat-header">
          <h3>HS Code Classifier</h3>
        </div>
        <div class="messages" id="messages"></div>
        <div class="options" id="options"></div>
        <div class="file-upload" id="fileUpload" style="display:none;">
          <input type="file" id="fileInput" accept=".pdf,.doc,.docx,.txt,.jpg,.png">
          <button onclick="this.uploadFile()">Upload</button>
        </div>
        <div class="input-area">
          <input type="text" id="messageInput" placeholder="Type here...">
          <button onclick="this.sendMessage()">Send</button>
        </div>
      </div>
    `;

    // Add mobile-specific styles
    this.addMobileStyles();
    
    // Add welcome message
    this.addMessage('Welcome! What product would you like to classify?', 'bot');
  }

  addMobileStyles() {
    const style = document.createElement('style');
    style.textContent = `
      .mobile-chat {
        max-width: 100%;
        height: 100vh;
        display: flex;
        flex-direction: column;
        font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      }
      .chat-header {
        background: #2196F3;
        color: white;
        padding: 15px;
        text-align: center;
      }
      .messages {
        flex: 1;
        overflow-y: auto;
        padding: 10px;
        background: #f5f5f5;
      }
      .message {
        margin: 10px 0;
        padding: 12px;
        border-radius: 18px;
        max-width: 80%;
        word-wrap: break-word;
      }
      .user-message {
        background: #2196F3;
        color: white;
        margin-left: auto;
        text-align: right;
      }
      .bot-message {
        background: white;
        border: 1px solid #e0e0e0;
      }
      .options {
        padding: 10px;
        display: flex;
        flex-wrap: wrap;
        gap: 8px;
      }
      .option-btn {
        padding: 8px 16px;
        border: 1px solid #2196F3;
        background: white;
        color: #2196F3;
        border-radius: 20px;
        font-size: 14px;
        cursor: pointer;
      }
      .input-area {
        display: flex;
        padding: 10px;
        background: white;
        border-top: 1px solid #e0e0e0;
      }
      .input-area input {
        flex: 1;
        padding: 12px;
        border: 1px solid #e0e0e0;
        border-radius: 20px;
        margin-right: 8px;
        font-size: 16px;
      }
      .input-area button {
        padding: 12px 20px;
        background: #2196F3;
        color: white;
        border: none;
        border-radius: 20px;
        cursor: pointer;
      }
    `;
    document.head.appendChild(style);
  }

  async sendMessage() {
    const input = document.getElementById('messageInput');
    const message = input.value.trim();
    if (!message) return;

    this.addMessage(message, 'user');
    input.value = '';

    try {
      const response = await fetch(`${this.apiUrl}/chat/message`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ message, sessionId: this.sessionId })
      });

      const result = await response.json();
      
      if (result.success) {
        this.addMessage(result.data.message, 'bot');
        this.showOptions(result.data.options);
        
        if (result.data.requiresFile) {
          document.getElementById('fileUpload').style.display = 'block';
        }
        
        if (result.data.structuredData) {
          this.showResults(result.data.structuredData);
        }
      }
    } catch (error) {
      this.addMessage('Sorry, something went wrong. Please try again.', 'bot');
    }
  }

  addMessage(text, sender) {
    const messagesDiv = document.getElementById('messages');
    const messageDiv = document.createElement('div');
    messageDiv.className = `message ${sender}-message`;
    messageDiv.innerHTML = text.replace(/\n/g, '<br>');
    messagesDiv.appendChild(messageDiv);
    messagesDiv.scrollTop = messagesDiv.scrollHeight;
  }

  showOptions(options) {
    const optionsDiv = document.getElementById('options');
    optionsDiv.innerHTML = '';
    
    if (options && options.length > 0) {
      options.forEach(option => {
        const btn = document.createElement('button');
        btn.className = 'option-btn';
        btn.textContent = option;
        btn.onclick = () => {
          document.getElementById('messageInput').value = option;
          this.sendMessage();
        };
        optionsDiv.appendChild(btn);
      });
    }
  }

  showResults(structuredData) {
    const resultsHtml = `
      <div style="background: #e8f5e8; padding: 15px; margin: 10px 0; border-radius: 8px;">
        <h4>🎯 Classification Complete!</h4>
        <p><strong>Product:</strong> ${structuredData.classification_summary?.product_name || 'N/A'}</p>
        <p><strong>Country:</strong> ${structuredData.classification_summary?.country || 'N/A'}</p>
        <p><strong>Recommended HS Code:</strong> ${structuredData.recommendations?.primary_hs_code || 'N/A'}</p>
        <p><strong>Confidence:</strong> ${structuredData.recommendations?.confidence_level || 'N/A'}</p>
      </div>
    `;
    
    document.getElementById('messages').innerHTML += resultsHtml;
  }
}

// Initialize mobile chatbot
const mobileChatbot = new MobileChatbot('chatbot-container', 'http://localhost:3000/api');
```

---

## Examples

### Example 1: Complete Product Classification

```javascript
// 1. Start conversation
const startResponse = await fetch('/api/chat', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    message: "steel pipes"
  })
});

// 2. Provide country
const countryResponse = await fetch('/api/chat', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    message: "India",
    conversationId: startResponse.data.conversationId
  })
});

// 3. Confirm product details
const confirmResponse = await fetch('/api/chat', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    message: "Yes, this is correct",
    conversationId: startResponse.data.conversationId
  })
});

// 4. Get complete classification
const classifyResponse = await fetch('/api/chat', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    message: "Yes, get complete HS classification",
    conversationId: startResponse.data.conversationId
  })
});

// 5. Get final precise codes
const finalResponse = await fetch('/api/chat', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    message: "Yes, get final precise codes",
    conversationId: startResponse.data.conversationId
  })
});
```

### Example 2: Datasheet Upload Classification

```javascript
// 1. Start with datasheet upload
const fileInput = document.getElementById('fileInput');
const file = fileInput.files[0];

const formData = new FormData();
formData.append('datasheet', file);
formData.append('message', 'Upload datasheet for classification');

const uploadResponse = await fetch('/api/chat', {
  method: 'POST',
  body: formData
});

// 2. Select product (if multiple found)
const selectResponse = await fetch('/api/chat', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    message: "1", // Select first product
    conversationId: uploadResponse.data.conversationId
  })
});

// 3. Get complete classification
const completeResponse = await fetch('/api/chat', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    message: "Yes, get complete HS classification",
    conversationId: uploadResponse.data.conversationId
  })
});
```

### Example 3: Direct Classification API

```javascript
const directClassification = async () => {
  const response = await fetch('/api/classify', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      description: "Digital printing machine",
      specifications: "High-resolution digital printing machine with automatic paper feeding, network connectivity, and duplex printing capabilities.",
      country: "United States"
    })
  });
  
  const result = await response.json();
  
  if (result.success) {
    const analysis = result.data.comprehensive_analysis;
    const precisecodes = result.data.precise_hs_codes;
    
    console.log('HS6 Code:', analysis.step6_openai_analysis.final_recommendation.best_hs6_code);
    console.log('Final Codes:', preciseodes.recommended_codes);
    console.log('Processing Time:', result.data.processing_time_seconds);
  }
};
```

---

## Performance Considerations

### Response Times
- **HS4 Classification**: 5-15 seconds
- **WCO Analysis**: 20-40 seconds  
- **Final Precise Codes**: 10-20 seconds
- **Total Workflow**: 35-75 seconds

### Rate Limits
- **OpenAI API**: Depends on your plan
- **External HS API**: Contact provider for limits
- **File Upload**: 10MB max file size

### Optimization Tips
1. **Cache Results**: Cache HS4 classifications for common products
2. **Batch Processing**: Process multiple products in parallel
3. **Async Operations**: Use async/await for better performance
4. **Error Retry**: Implement exponential backoff for API failures

---

## Support and Maintenance

### Monitoring
- Monitor OpenAI API usage and costs
- Track classification accuracy and user feedback
- Monitor external API availability
- Log processing times and errors

### Updates
- **WCO Documents**: Update annually with new WCO releases
- **Country Support**: Add new countries as needed
- **API Versions**: Keep external APIs updated

### Troubleshooting
1. **Check API Keys**: Ensure all API keys are valid
2. **Verify WCO Files**: Ensure WCO documents are properly formatted
3. **Monitor Logs**: Check application logs for errors
4. **Test Endpoints**: Regularly test all API endpoints

---

## License and Terms

This API documentation is provided for integration purposes. Please ensure compliance with:
- OpenAI API Terms of Service
- WCO Document Usage Rights
- External API Provider Terms
- Local Data Protection Regulations

