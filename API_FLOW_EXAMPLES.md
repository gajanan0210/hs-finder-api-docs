# HS Code Finder API Flow Examples

## Overview

This document shows the complete API request/response flow for both scenarios:
1. **Scenario A**: User accepts API specifications
2. **Scenario B**: User rejects specifications and uploads datasheet

---

## 🎯 **Scenario A: User Accepts API Specifications**

### Step 1: Initial Product Query

**Request:**
```bash
POST http://localhost:8000/api/chat/message
Content-Type: application/json

{
  "message": "Find HS code for laptop computers",
  "sessionId": "test-session-accept-123"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "message": "I found the product \"laptop computers\" but I need to know the country. Please select a country or type the country name:",
    "sessionId": "test-session-accept-123",
    "conversationState": "awaiting_country",
    "options": [
      "China",
      "United States",
      "Germany",
      "Japan",
      "United Kingdom",
      "France",
      "Italy",
      "Canada"
    ],
    "requiresFile": false
  }
}
```

### Step 2: Country Selection

**Request:**
```bash
POST http://localhost:8000/api/chat/message
Content-Type: application/json

{
  "message": "india",
  "sessionId": "test-session-accept-123"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "message": "✅ **Found Product Information**\n\n**Product Name:** Portable digital automatic data processing machines (laptops/notebooks; ≤10 kg, with CPU, keyboard, and display)\n**Country:** India\n\n**📋 Specifications:** This product is classified as a portable digital automatic data processing machine, specifically designed for personal computing applications. It weighs no more than 10 kg and is equipped with essential components including a central processing unit (CPU), a keyboard, and a display, which are integral for its operation. The machine is constructed from various materials typically including plastics and metals, ensuring durability and portability. Its primary function is to perform data processing tasks, enabling users to execute software applications, manage files, and connect to networks. Key attributes may include a battery capacity that supports several hours of operation, dimensions that facilitate easy transport, and connectivity options such as USB ports, HDMI outputs, and wireless capabilities. This classification encompasses devices that serve both personal and professional computing needs, making them versatile tools in modern digital environments.\n\n**Is this the product you're looking for?**",
    "sessionId": "test-session-accept-123",
    "conversationState": "product_confirmation",
    "options": null,
    "requiresFile": false
  }
}
```

### Step 3: Product Confirmation (Accept)

**Request:**
```bash
POST http://localhost:8000/api/chat/message
Content-Type: application/json

{
  "message": "yes",
  "sessionId": "test-session-accept-123"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "message": "Perfect! ✅ Now I'll analyze this product for HS code classification.\n\n🔄 **Getting HS4 Classifications...**\n\nAnalyzing product specifications with AI to find the top 10 most relevant HS4 codes...",
    "sessionId": "test-session-accept-123",
    "conversationState": "hs4_completed",
    "options": null,
    "requiresFile": false
  }
}
```

### Step 4: Continue to HS6 Analysis

**Request:**
```bash
POST http://localhost:8000/api/chat/message
Content-Type: application/json

{
  "message": "continue",
  "sessionId": "test-session-accept-123"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "message": "🚀 Starting COMPREHENSIVE WCO document analysis for HS6 classification\n\n🔍 Using ALL 10 HS4 codes for comprehensive analysis: 8471, 8473, 8517, 8528, 8543, 8507, 8470, 8472, 8523, 8518\n\n📚 Starting WCO document analysis for HS6 classification...",
    "sessionId": "test-session-accept-123",
    "conversationState": "wco_analysis_completed",
    "options": null,
    "requiresFile": false
  }
}
```

### Step 5: Final Classification

**Request:**
```bash
POST http://localhost:8000/api/chat/message
Content-Type: application/json

{
  "message": "yes",
  "sessionId": "test-session-accept-123"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "message": "🎉 **Final Classification Complete!**\n\n📊 **Final HS Code:** 84713010\n📋 **Description:** Personal computer\n🎯 **Confidence:** 98%\n\n✅ Classification completed successfully!",
    "sessionId": "test-session-accept-123",
    "conversationState": "classification_completed",
    "options": null,
    "requiresFile": false,
    "structuredData": {
      "topCode": {
        "code": "8471.30",
        "description": "Portable automatic data processing machines not exceeding 10 kg, consisting of at least a CPU, a keyboard and a display.",
        "confidence": 94
      },
      "alternativeCodes": [
        {
          "code": "8470.90",
          "description": "Other calculating machines and devices with calculating functions.",
          "confidence": 30
        }
      ],
      "whyThisCode": {
        "exactCodeDescription": "Portable digital automatic data processing machine (laptop/notebook) weighing not more than 10 kg, equipped with a CPU, keyboard, and display—intended for general-purpose personal computing.",
        "keywords": ["laptop", "portable ADP machine", "≤10 kg", "CPU", "keyboard", "display", "battery-powered", "notebook", "general-purpose computing"]
      },
      "featureExtraction": [
        {
          "label": "Form Factor & Weight",
          "description": "Portable laptop/notebook design with total weight not exceeding 10 kg, optimized for mobility and everyday transport."
        },
        {
          "label": "Processing & Memory",
          "description": "Integrated central processing unit (CPU) capable of running general-purpose software applications; supports system memory for multitasking and data processing."
        },
        {
          "label": "Display & Input",
          "description": "Built-in display panel paired with an integrated physical keyboard, meeting the requirement of display-and-keyboard-equipped ADP machines."
        },
        {
          "label": "Power & Battery",
          "description": "Rechargeable battery enabling several hours of untethered operation, suitable for portable use cases."
        },
        {
          "label": "Connectivity & I/O",
          "description": "Multiple interfaces including USB ports, HDMI output, and wireless networking (e.g., Wi‑Fi/Bluetooth) for peripheral and network access."
        }
      ],
      "exclusions": [
        {
          "code": "8470",
          "description": "Calculating machines and devices with calculating functions only; the product is a general-purpose ADP machine, not a dedicated calculator."
        },
        {
          "code": "8523",
          "description": "Discs, tapes and other storage media; the product is a computing machine, not standalone recorded/unrecorded media."
        }
      ],
      "decisionLogic": {
        "confidenceScore": 93,
        "factors": [
          {
            "factor": "Meets portable ADP criteria (CPU, keyboard, display, ≤10 kg) aligned with legal notes",
            "weight": 35
          },
          {
            "factor": "Designed for general-purpose computing (personal/professional applications)",
            "weight": 30
          },
          {
            "factor": "Integrated features typical of laptops (battery operation and diverse I/O connectivity)",
            "weight": 25
          }
        ]
      },
      "finalHSCode": {
        "code": "84713010",
        "description": "Personal computer",
        "confidenceScore": 98,
        "reasoning": "This code is the most specific and directly matches the product description of a portable digital automatic data processing machine designed for personal computing applications."
      }
    }
  }
}
```

---

## 🔄 **Scenario B: User Rejects Specifications and Uploads Datasheet**

### Steps 1-2: Same as Scenario A
(Initial query and country selection remain the same)

### Step 3: Product Confirmation (Reject)

**Request:**
```bash
POST http://localhost:8000/api/chat/message
Content-Type: application/json

{
  "message": "no",
  "sessionId": "test-session-reject-123"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "message": "I understand the specifications don't match your product. Please upload a product datasheet (PDF, DOC, DOCX, TXT, or image) for more accurate analysis.\n\n📎 **Supported file formats:**\n• PDF documents\n• Word documents (DOC, DOCX)\n• Text files (TXT)\n• Images (JPG, PNG)\n\n**Maximum file size:** 10MB",
    "sessionId": "test-session-reject-123",
    "conversationState": "awaiting_file_upload",
    "options": null,
    "requiresFile": true
  }
}
```

### Step 4: File Upload

**Request:**
```bash
POST http://localhost:8000/api/chat/upload-datasheet
Content-Type: multipart/form-data

Form Data:
- file: [Binary file data - e.g., laptop-datasheet.pdf]
- sessionId: test-session-reject-123
```

**Response:**
```json
{
  "success": true,
  "data": {
    "message": "📎 **File uploaded successfully!**\n\n**File:** laptop-datasheet.pdf\n**Size:** 245 KB\n**Status:** ✅ Processed successfully\n\n🔍 **Extracted Product Information:**\n**Product:** Dell Latitude 7420 Laptop\n**Specifications:** Intel Core i7-1185G7 processor, 16GB DDR4 RAM, 512GB SSD, 14-inch FHD display, Windows 11 Pro, Wi-Fi 6, Bluetooth 5.1, USB-C, HDMI, weight 1.4kg\n\n🎯 **Getting HS4 classifications from datasheet...**\n\nAnalyzing extracted specifications with AI to find the top 10 most relevant HS4 codes...",
    "sessionId": "test-session-reject-123",
    "conversationState": "hs4_completed",
    "options": null,
    "requiresFile": false
  }
}
```

### Step 5: Continue to HS6 Analysis (Same as Scenario A)

**Request:**
```bash
POST http://localhost:8000/api/chat/message
Content-Type: application/json

{
  "message": "continue",
  "sessionId": "test-session-reject-123"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "message": "🚀 Starting COMPREHENSIVE WCO document analysis for HS6 classification\n\n🔍 Using ALL 10 HS4 codes for comprehensive analysis: 8471, 8473, 8517, 8528, 8543, 8507, 8470, 8472, 8523, 8518\n\n📚 Starting WCO document analysis for HS6 classification...",
    "sessionId": "test-session-reject-123",
    "conversationState": "wco_analysis_completed",
    "options": null,
    "requiresFile": false
  }
}
```

### Step 6: Final Classification (Enhanced with Datasheet Data)

**Request:**
```bash
POST http://localhost:8000/api/chat/message
Content-Type: application/json

{
  "message": "yes",
  "sessionId": "test-session-reject-123"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "message": "🎉 **Final Classification Complete!**\n\n📊 **Final HS Code:** 84713010\n📋 **Description:** Personal computer\n🎯 **Confidence:** 99%\n\n✅ Classification completed successfully with datasheet analysis!",
    "sessionId": "test-session-reject-123",
    "conversationState": "classification_completed",
    "options": null,
    "requiresFile": false,
    "structuredData": {
      "topCode": {
        "code": "8471.30",
        "description": "Portable automatic data processing machines not exceeding 10 kg, consisting of at least a CPU, a keyboard and a display.",
        "confidence": 96
      },
      "alternativeCodes": [
        {
          "code": "8470.90",
          "description": "Other calculating machines and devices with calculating functions.",
          "confidence": 25
        }
      ],
      "whyThisCode": {
        "exactCodeDescription": "Dell Latitude 7420 Laptop - Portable digital automatic data processing machine weighing 1.4kg, equipped with Intel Core i7 CPU, integrated keyboard, and 14-inch FHD display—designed for professional computing applications.",
        "keywords": ["Dell Latitude", "laptop", "portable ADP machine", "1.4kg", "Intel Core i7", "CPU", "keyboard", "14-inch display", "professional computing"]
      },
      "featureExtraction": [
        {
          "label": "Processor & Performance",
          "description": "Intel Core i7-1185G7 processor with integrated graphics, designed for high-performance computing tasks and professional applications."
        },
        {
          "label": "Memory & Storage",
          "description": "16GB DDR4 RAM for multitasking capability and 512GB SSD for fast data access and storage."
        },
        {
          "label": "Display & Form Factor",
          "description": "14-inch Full HD (1920x1080) display integrated with laptop chassis, weighing only 1.4kg for maximum portability."
        },
        {
          "label": "Operating System & Software",
          "description": "Windows 11 Pro operating system providing general-purpose computing capabilities for business and personal use."
        },
        {
          "label": "Connectivity & I/O",
          "description": "Wi-Fi 6, Bluetooth 5.1, USB-C, HDMI ports providing comprehensive connectivity options for modern computing needs."
        }
      ],
      "exclusions": [
        {
          "code": "8470",
          "description": "Calculating machines and devices with calculating functions only; the Dell Latitude is a general-purpose laptop computer, not a dedicated calculator."
        },
        {
          "code": "8517",
          "description": "Telephone sets and communication equipment; while the laptop has communication capabilities, its primary function is data processing, not telecommunications."
        }
      ],
      "decisionLogic": {
        "confidenceScore": 96,
        "factors": [
          {
            "factor": "Exact match to portable ADP machine criteria: weight 1.4kg (≤10kg), has CPU, keyboard, and display",
            "weight": 40
          },
          {
            "factor": "Detailed specifications from datasheet confirm general-purpose computing design",
            "weight": 35
          },
          {
            "factor": "Professional laptop classification with business-grade features and Windows 11 Pro",
            "weight": 25
          }
        ]
      },
      "finalHSCode": {
        "code": "84713010",
        "description": "Personal computer",
        "confidenceScore": 99,
        "reasoning": "Based on detailed datasheet analysis, this Dell Latitude 7420 is definitively a personal computer designed for professional use, with all specifications confirming classification under 84713010."
      },
      "datasheetSource": {
        "filename": "laptop-datasheet.pdf",
        "extractedProduct": "Dell Latitude 7420 Laptop",
        "extractionConfidence": 98,
        "keySpecifications": [
          "Intel Core i7-1185G7 processor",
          "16GB DDR4 RAM",
          "512GB SSD storage",
          "14-inch FHD display",
          "Weight: 1.4kg",
          "Windows 11 Pro"
        ]
      }
    }
  }
}
```

---

## 🔍 **Key Differences Between Scenarios**

### **Scenario A (Accept API Specs):**
- **Data Source:** External product API
- **Specifications:** Generic product category descriptions
- **Confidence:** Good (93-95%)
- **Processing:** Standard API-based classification

### **Scenario B (Upload Datasheet):**
- **Data Source:** User-uploaded datasheet
- **Specifications:** Specific product model with detailed specs
- **Confidence:** Higher (96-99%)
- **Processing:** Enhanced with document analysis
- **Additional Data:** `datasheetSource` object with extraction details

---

## 📋 **API Endpoints Summary**

### **Chat Message Endpoint:**
```
POST /api/chat/message
Content-Type: application/json
Body: {"message": "string", "sessionId": "string"}
```

### **File Upload Endpoint:**
```
POST /api/chat/upload-datasheet
Content-Type: multipart/form-data
Body: FormData with 'file' and 'sessionId'
```

---

## 🎯 **Conversation State Flow**

### **Scenario A Flow:**
```
initial → awaiting_country → product_confirmation → hs4_completed → wco_analysis_completed → classification_completed
```

### **Scenario B Flow:**
```
initial → awaiting_country → product_confirmation → awaiting_file_upload → hs4_completed → wco_analysis_completed → classification_completed
```

---

## 🔧 **Testing Both Scenarios**

### **Test Scenario A (Accept):**
```bash
# Use sessionId: test-accept-123
# Follow steps 1-5 with "yes" for product confirmation
```

### **Test Scenario B (Reject + Upload):**
```bash
# Use sessionId: test-reject-123  
# Follow steps 1-2, then "no" for confirmation, then upload file
```

This comprehensive flow shows exactly how the API behaves in both scenarios, with detailed request/response examples for each step.