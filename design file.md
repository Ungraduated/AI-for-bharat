# AI-Assisted Government Schemes Discovery Platform - Design Document

## Project Overview

An AI-powered web platform that helps students and citizens discover government schemes, scholarships, and welfare programs through natural language search in multiple Indian languages. The platform addresses the critical gap in accessibility by providing voice-first interaction, multilingual support, and simplified explanations of complex government information.

## Problem Statement

- **Information Scattered**: Government schemes information spread across multiple platforms
- **Language Barrier**: Most information available only in English or technical language
- **Accessibility Issues**: Complex interfaces unsuitable for low-literacy users
- **Eligibility Confusion**: Citizens unable to determine their eligibility for various schemes
- **Digital Divide**: Limited access for rural and underprivileged populations

## Solution Approach

### Core Features
1. **Voice-First Interface**: Natural language search in regional languages
2. **AI-Powered Search**: Intelligent matching of user queries to relevant schemes
3. **Simplified Explanations**: Complex government language converted to easy-to-understand format
4. **Multilingual Support**: Content available in Hindi, English, and major regional languages
5. **AI Guidance System**: Step-by-step platform navigation assistance
6. **Eligibility Checker**: Automated eligibility assessment based on user profile

## Technology Stack

### Frontend Technologies
- **React.js**: Component-based UI development
- **Bootstrap 5**: Responsive design framework
- **HTML5**: Semantic markup and accessibility
- **CSS3**: Custom styling and animations
- **JavaScript (ES6+)**: Interactive functionality
- **Web Speech API**: Voice recognition and synthesis

### Backend Technologies
- **Node.js**: Server-side JavaScript runtime
- **Express.js**: Web application framework
- **MySQL**: Relational database management
- **JWT**: Authentication and authorization
- **Multer**: File upload handling

### AI Integration
- **Google Gemini API**: Natural language processing
- **LibreTranslate**: Multi-language translation
- **Speech Recognition API**: Voice input processing
- **Text-to-Speech API**: Audio output generation

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client Layer                             │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   Web Browser   │   Mobile Web    │   Voice Interface           │
│   (React App)   │   (PWA)         │   (Speech API)              │
└─────────────────┴─────────────────┴─────────────────────────────┘
                                │
                         ┌──────┴──────┐
                         │   Frontend  │
                         │   (React +  │
                         │   Bootstrap)│
                         └──────┬──────┘
                                │
┌─────────────────────────────────────────────────────────────────┐
│                      Backend Layer                              │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   API Server    │   AI Service    │   Authentication            │
│   (Express.js)  │   (Gemini)      │   (JWT)                     │
└─────────────────┴─────────────────┴─────────────────────────────┘
                                │
┌─────────────────────────────────────────────────────────────────┐
│                       Data Layer                                │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   MySQL DB      │   File Storage  │   External APIs             │
│   (Schemes)     │   (Documents)   │   (Translation)             │
└─────────────────┴─────────────────┴─────────────────────────────┘
```

## Database Design (MySQL)

### Core Tables Structure

#### 1. Users Table
```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE,
    phone VARCHAR(15) UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(100),
    date_of_birth DATE,
    gender ENUM('male', 'female', 'other'),
    category ENUM('general', 'obc', 'sc', 'st', 'ews'),
    disability BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);
```

#### 2. User Profiles Table
```sql
CREATE TABLE user_profiles (
    profile_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    state VARCHAR(50),
    district VARCHAR(50),
    pincode VARCHAR(10),
    education_level ENUM('below_10th', '10th', '12th', 'diploma', 'graduate', 'postgraduate', 'phd'),
    field_of_study VARCHAR(100),
    employment_status ENUM('student', 'unemployed', 'employed', 'self_employed'),
    annual_income DECIMAL(12,2),
    family_income DECIMAL(12,2),
    preferred_language VARCHAR(10) DEFAULT 'hi',
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE
);
```

#### 3. Schemes Table
```sql
CREATE TABLE schemes (
    scheme_id INT PRIMARY KEY AUTO_INCREMENT,
    scheme_name VARCHAR(255) NOT NULL,
    scheme_code VARCHAR(50) UNIQUE,
    category ENUM('scholarship', 'welfare', 'employment', 'healthcare', 'housing', 'agriculture'),
    department VARCHAR(100),
    ministry VARCHAR(100),
    description TEXT,
    benefits TEXT,
    eligibility_criteria TEXT,
    application_process TEXT,
    required_documents TEXT,
    application_deadline DATE,
    scheme_amount DECIMAL(12,2),
    target_beneficiaries VARCHAR(255),
    state_specific VARCHAR(50),
    official_website VARCHAR(255),
    contact_info TEXT,
    status ENUM('active', 'inactive', 'expired') DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

#### 4. Scheme Translations Table
```sql
CREATE TABLE scheme_translations (
    translation_id INT PRIMARY KEY AUTO_INCREMENT,
    scheme_id INT NOT NULL,
    language_code VARCHAR(10) NOT NULL,
    translated_name VARCHAR(255),
    translated_description TEXT,
    translated_eligibility TEXT,
    translated_benefits TEXT,
    translated_process TEXT,
    FOREIGN KEY (scheme_id) REFERENCES schemes(scheme_id) ON DELETE CASCADE,
    UNIQUE KEY unique_scheme_language (scheme_id, language_code)
);
```

#### 5. Search Logs Table
```sql
CREATE TABLE search_logs (
    log_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT,
    search_query TEXT NOT NULL,
    search_language VARCHAR(10) DEFAULT 'en',
    search_type ENUM('text', 'voice') DEFAULT 'text',
    results_count INT DEFAULT 0,
    ip_address VARCHAR(45),
    user_agent TEXT,
    session_id VARCHAR(255),
    search_timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE SET NULL
);
```

#### 6. User Saved Schemes Table
```sql
CREATE TABLE user_saved_schemes (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    scheme_id INT NOT NULL,
    saved_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    notes TEXT,
    application_status ENUM('not_applied', 'applied', 'approved', 'rejected') DEFAULT 'not_applied',
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (scheme_id) REFERENCES schemes(scheme_id) ON DELETE CASCADE,
    UNIQUE KEY unique_user_scheme (user_id, scheme_id)
);
```

#### 7. Eligibility Rules Table
```sql
CREATE TABLE eligibility_rules (
    rule_id INT PRIMARY KEY AUTO_INCREMENT,
    scheme_id INT NOT NULL,
    rule_type ENUM('age', 'income', 'education', 'category', 'state', 'gender'),
    rule_operator ENUM('equals', 'greater_than', 'less_than', 'between', 'in', 'not_in'),
    rule_value VARCHAR(255),
    rule_value_max VARCHAR(255), -- For 'between' operator
    is_mandatory BOOLEAN DEFAULT TRUE,
    FOREIGN KEY (scheme_id) REFERENCES schemes(scheme_id) ON DELETE CASCADE
);
```

### Database Indexes for Performance
```sql
-- Search optimization indexes
CREATE INDEX idx_schemes_category ON schemes(category);
CREATE INDEX idx_schemes_state ON schemes(state_specific);
CREATE INDEX idx_schemes_status ON schemes(status);
CREATE FULLTEXT INDEX idx_schemes_search ON schemes(scheme_name, description, benefits);

-- User profile indexes
CREATE INDEX idx_user_profiles_state ON user_profiles(state);
CREATE INDEX idx_user_profiles_education ON user_profiles(education_level);
CREATE INDEX idx_user_profiles_income ON user_profiles(annual_income);

-- Search logs indexes
CREATE INDEX idx_search_logs_user ON search_logs(user_id);
CREATE INDEX idx_search_logs_timestamp ON search_logs(search_timestamp);
```

## Frontend Architecture (React + Bootstrap)

### Component Structure
```
src/
├── components/
│   ├── common/
│   │   ├── Header.jsx
│   │   ├── Footer.jsx
│   │   ├── Navbar.jsx
│   │   ├── LanguageSelector.jsx
│   │   ├── LoadingSpinner.jsx
│   │   └── ErrorBoundary.jsx
│   ├── search/
│   │   ├── SearchBar.jsx
│   │   ├── VoiceSearch.jsx
│   │   ├── SearchFilters.jsx
│   │   ├── SearchResults.jsx
│   │   └── SearchSuggestions.jsx
│   ├── schemes/
│   │   ├── SchemeCard.jsx
│   │   ├── SchemeDetails.jsx
│   │   ├── EligibilityChecker.jsx
│   │   ├── SchemeComparison.jsx
│   │   └── ApplicationGuide.jsx
│   ├── user/
│   │   ├── UserProfile.jsx
│   │   ├── Dashboard.jsx
│   │   ├── SavedSchemes.jsx
│   │   ├── ApplicationTracker.jsx
│   │   └── Settings.jsx
│   ├── ai/
│   │   ├── AIAssistant.jsx
│   │   ├── VoiceGuide.jsx
│   │   ├── ChatInterface.jsx
│   │   └── TutorialModal.jsx
│   └── auth/
│       ├── Login.jsx
│       ├── Register.jsx
│       ├── ForgotPassword.jsx
│       └── ProfileSetup.jsx
├── pages/
│   ├── Home.jsx
│   ├── Search.jsx
│   ├── SchemeDetails.jsx
│   ├── Dashboard.jsx
│   ├── Profile.jsx
│   └── About.jsx
├── hooks/
│   ├── useAuth.js
│   ├── useSearch.js
│   ├── useVoice.js
│   ├── useTranslation.js
│   └── useLocalStorage.js
├── services/
│   ├── api.js
│   ├── auth.js
│   ├── search.js
│   ├── voice.js
│   └── translation.js
├── utils/
│   ├── constants.js
│   ├── helpers.js
│   ├── validators.js
│   └── formatters.js
└── styles/
    ├── global.css
    ├── components.css
    ├── responsive.css
    └── accessibility.css
```

### Key React Components

#### 1. Voice Search Component
```jsx
import React, { useState, useEffect } from 'react';
import { Mic, MicOff, Volume2 } from 'lucide-react';

const VoiceSearch = ({ onSearchResult, language = 'hi-IN' }) => {
  const [isListening, setIsListening] = useState(false);
  const [transcript, setTranscript] = useState('');
  const [recognition, setRecognition] = useState(null);

  useEffect(() => {
    if ('webkitSpeechRecognition' in window) {
      const speechRecognition = new window.webkitSpeechRecognition();
      speechRecognition.continuous = false;
      speechRecognition.interimResults = true;
      speechRecognition.lang = language;

      speechRecognition.onstart = () => setIsListening(true);
      speechRecognition.onend = () => setIsListening(false);
      
      speechRecognition.onresult = (event) => {
        const current = event.resultIndex;
        const transcript = event.results[current][0].transcript;
        setTranscript(transcript);
        
        if (event.results[current].isFinal) {
          onSearchResult(transcript);
        }
      };

      setRecognition(speechRecognition);
    }
  }, [language, onSearchResult]);

  const startListening = () => {
    if (recognition) {
      recognition.start();
    }
  };

  const stopListening = () => {
    if (recognition) {
      recognition.stop();
    }
  };

  return (
    <div className="voice-search-container">
      <button
        className={`btn btn-primary voice-btn ${isListening ? 'listening' : ''}`}
        onClick={isListening ? stopListening : startListening}
        disabled={!recognition}
      >
        {isListening ? <MicOff size={24} /> : <Mic size={24} />}
        <span className="ms-2">
          {isListening ? 'सुन रहा है...' : 'बोलें'}
        </span>
      </button>
      
      {transcript && (
        <div className="transcript-display mt-2">
          <small className="text-muted">आपने कहा: </small>
          <span>{transcript}</span>
        </div>
      )}
    </div>
  );
};

export default VoiceSearch;
```

#### 2. AI Assistant Component
```jsx
import React, { useState } from 'react';
import { MessageCircle, X, Volume2 } from 'lucide-react';

const AIAssistant = () => {
  const [isOpen, setIsOpen] = useState(false);
  const [messages, setMessages] = useState([
    {
      type: 'bot',
      text: 'नमस्ते! मैं आपकी सरकारी योजनाओं की खोज में मदद करूंगा। आप क्या जानना चाहते हैं?',
      timestamp: new Date()
    }
  ]);
  const [inputText, setInputText] = useState('');

  const speakText = (text) => {
    if ('speechSynthesis' in window) {
      const utterance = new SpeechSynthesisUtterance(text);
      utterance.lang = 'hi-IN';
      speechSynthesis.speak(utterance);
    }
  };

  const sendMessage = async () => {
    if (!inputText.trim()) return;

    const userMessage = {
      type: 'user',
      text: inputText,
      timestamp: new Date()
    };

    setMessages(prev => [...prev, userMessage]);
    setInputText('');

    // Simulate AI response (replace with actual API call)
    setTimeout(() => {
      const botResponse = {
        type: 'bot',
        text: 'मैं आपके सवाल का जवाब खोज रहा हूं...',
        timestamp: new Date()
      };
      setMessages(prev => [...prev, botResponse]);
    }, 1000);
  };

  return (
    <>
      {/* AI Assistant Toggle Button */}
      <button
        className="btn btn-primary ai-assistant-toggle"
        onClick={() => setIsOpen(!isOpen)}
        style={{
          position: 'fixed',
          bottom: '20px',
          right: '20px',
          borderRadius: '50%',
          width: '60px',
          height: '60px',
          zIndex: 1000
        }}
      >
        <MessageCircle size={24} />
      </button>

      {/* AI Assistant Chat Window */}
      {isOpen && (
        <div className="ai-assistant-window card" style={{
          position: 'fixed',
          bottom: '90px',
          right: '20px',
          width: '350px',
          height: '500px',
          zIndex: 1000,
          boxShadow: '0 4px 20px rgba(0,0,0,0.15)'
        }}>
          <div className="card-header d-flex justify-content-between align-items-center">
            <h6 className="mb-0">AI सहायक</h6>
            <button
              className="btn btn-sm btn-outline-secondary"
              onClick={() => setIsOpen(false)}
            >
              <X size={16} />
            </button>
          </div>
          
          <div className="card-body d-flex flex-column" style={{ height: '400px' }}>
            <div className="messages-container flex-grow-1 overflow-auto mb-3">
              {messages.map((message, index) => (
                <div
                  key={index}
                  className={`message mb-2 ${message.type === 'user' ? 'text-end' : ''}`}
                >
                  <div
                    className={`d-inline-block p-2 rounded ${
                      message.type === 'user'
                        ? 'bg-primary text-white'
                        : 'bg-light text-dark'
                    }`}
                    style={{ maxWidth: '80%' }}
                  >
                    {message.text}
                    {message.type === 'bot' && (
                      <button
                        className="btn btn-sm ms-2"
                        onClick={() => speakText(message.text)}
                      >
                        <Volume2 size={12} />
                      </button>
                    )}
                  </div>
                </div>
              ))}
            </div>
            
            <div className="input-group">
              <input
                type="text"
                className="form-control"
                placeholder="अपना सवाल टाइप करें..."
                value={inputText}
                onChange={(e) => setInputText(e.target.value)}
                onKeyPress={(e) => e.key === 'Enter' && sendMessage()}
              />
              <button className="btn btn-primary" onClick={sendMessage}>
                भेजें
              </button>
            </div>
          </div>
        </div>
      )}
    </>
  );
};

export default AIAssistant;
```

#### 3. Scheme Card Component
```jsx
import React from 'react';
import { Heart, ExternalLink, CheckCircle, XCircle } from 'lucide-react';

const SchemeCard = ({ scheme, userProfile, onSave, onViewDetails }) => {
  const checkEligibility = () => {
    // Simplified eligibility check logic
    if (!userProfile) return 'unknown';
    
    // Add your eligibility logic here
    return 'eligible'; // or 'not_eligible' or 'unknown'
  };

  const eligibilityStatus = checkEligibility();

  const getEligibilityBadge = () => {
    switch (eligibilityStatus) {
      case 'eligible':
        return (
          <span className="badge bg-success">
            <CheckCircle size={14} className="me-1" />
            पात्र हैं
          </span>
        );
      case 'not_eligible':
        return (
          <span className="badge bg-danger">
            <XCircle size={14} className="me-1" />
            पात्र नहीं
          </span>
        );
      default:
        return (
          <span className="badge bg-warning">
            जांच आवश्यक
          </span>
        );
    }
  };

  return (
    <div className="card scheme-card h-100">
      <div className="card-body">
        <div className="d-flex justify-content-between align-items-start mb-2">
          <h5 className="card-title">{scheme.scheme_name}</h5>
          <button
            className="btn btn-outline-danger btn-sm"
            onClick={() => onSave(scheme.scheme_id)}
          >
            <Heart size={16} />
          </button>
        </div>
        
        <div className="mb-2">
          {getEligibilityBadge()}
          <span className="badge bg-info ms-2">{scheme.category}</span>
        </div>
        
        <p className="card-text text-muted">
          {scheme.description?.substring(0, 150)}...
        </p>
        
        <div className="scheme-details mb-3">
          <small className="text-muted d-block">
            <strong>विभाग:</strong> {scheme.department}
          </small>
          {scheme.scheme_amount && (
            <small className="text-muted d-block">
              <strong>राशि:</strong> ₹{scheme.scheme_amount.toLocaleString('hi-IN')}
            </small>
          )}
          {scheme.application_deadline && (
            <small className="text-muted d-block">
              <strong>अंतिम तिथि:</strong> {new Date(scheme.application_deadline).toLocaleDateString('hi-IN')}
            </small>
          )}
        </div>
        
        <div className="d-flex gap-2">
          <button
            className="btn btn-primary btn-sm flex-grow-1"
            onClick={() => onViewDetails(scheme.scheme_id)}
          >
            विवरण देखें
          </button>
          {scheme.official_website && (
            <a
              href={scheme.official_website}
              target="_blank"
              rel="noopener noreferrer"
              className="btn btn-outline-primary btn-sm"
            >
              <ExternalLink size={16} />
            </a>
          )}
        </div>
      </div>
    </div>
  );
};

export default SchemeCard;
```

## Backend API Design (Express.js)

### API Endpoints Structure

#### 1. Authentication Routes
```javascript
// routes/auth.js
const express = require('express');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');
const router = express.Router();

// User Registration
router.post('/register', async (req, res) => {
  try {
    const { username, email, phone, password, full_name } = req.body;
    
    // Hash password
    const password_hash = await bcrypt.hash(password, 10);
    
    // Insert user into database
    const query = `
      INSERT INTO users (username, email, phone, password_hash, full_name)
      VALUES (?, ?, ?, ?, ?)
    `;
    
    const [result] = await db.execute(query, [username, email, phone, password_hash, full_name]);
    
    // Generate JWT token
    const token = jwt.sign(
      { user_id: result.insertId, username },
      process.env.JWT_SECRET,
      { expiresIn: '24h' }
    );
    
    res.status(201).json({
      success: true,
      message: 'User registered successfully',
      token,
      user: { user_id: result.insertId, username, email }
    });
  } catch (error) {
    res.status(500).json({ success: false, message: error.message });
  }
});

// User Login
router.post('/login', async (req, res) => {
  try {
    const { username, password } = req.body;
    
    // Find user
    const [users] = await db.execute(
      'SELECT * FROM users WHERE username = ? OR email = ?',
      [username, username]
    );
    
    if (users.length === 0) {
      return res.status(401).json({ success: false, message: 'Invalid credentials' });
    }
    
    const user = users[0];
    
    // Verify password
    const isValidPassword = await bcrypt.compare(password, user.password_hash);
    if (!isValidPassword) {
      return res.status(401).json({ success: false, message: 'Invalid credentials' });
    }
    
    // Generate token
    const token = jwt.sign(
      { user_id: user.user_id, username: user.username },
      process.env.JWT_SECRET,
      { expiresIn: '24h' }
    );
    
    res.json({
      success: true,
      token,
      user: {
        user_id: user.user_id,
        username: user.username,
        email: user.email,
        full_name: user.full_name
      }
    });
  } catch (error) {
    res.status(500).json({ success: false, message: error.message });
  }
});

module.exports = router;
```

#### 2. Search Routes
```javascript
// routes/search.js
const express = require('express');
const router = express.Router();

// Text Search
router.post('/text', async (req, res) => {
  try {
    const { query, language = 'hi', filters = {} } = req.body;
    const user_id = req.user?.user_id;
    
    // Log search query
    await logSearch(user_id, query, language, 'text', req);
    
    // Build search query
    let searchQuery = `
      SELECT s.*, st.translated_name, st.translated_description
      FROM schemes s
      LEFT JOIN scheme_translations st ON s.scheme_id = st.scheme_id AND st.language_code = ?
      WHERE s.status = 'active'
    `;
    
    const queryParams = [language];
    
    // Add full-text search
    if (query) {
      searchQuery += ` AND (MATCH(s.scheme_name, s.description) AGAINST(? IN NATURAL LANGUAGE MODE)
                       OR s.scheme_name LIKE ? OR s.description LIKE ?)`;
      queryParams.push(query, `%${query}%`, `%${query}%`);
    }
    
    // Add filters
    if (filters.category) {
      searchQuery += ` AND s.category = ?`;
      queryParams.push(filters.category);
    }
    
    if (filters.state) {
      searchQuery += ` AND (s.state_specific IS NULL OR s.state_specific = ?)`;
      queryParams.push(filters.state);
    }
    
    searchQuery += ` ORDER BY s.created_at DESC LIMIT 20`;
    
    const [schemes] = await db.execute(searchQuery, queryParams);
    
    // Process results for user's eligibility
    const processedSchemes = await Promise.all(
      schemes.map(async (scheme) => {
        if (user_id) {
          scheme.eligibility_status = await checkUserEligibility(user_id, scheme.scheme_id);
        }
        return scheme;
      })
    );
    
    res.json({
      success: true,
      data: processedSchemes,
      total: processedSchemes.length
    });
  } catch (error) {
    res.status(500).json({ success: false, message: error.message });
  }
});

// Voice Search
router.post('/voice', async (req, res) => {
  try {
    const { audio_data, language = 'hi-IN' } = req.body;
    
    // Process voice input (integrate with speech-to-text service)
    const transcript = await processVoiceInput(audio_data, language);
    
    // Use AI to understand intent and extract search parameters
    const searchParams = await processWithAI(transcript, language);
    
    // Perform search with extracted parameters
    const results = await performSearch(searchParams);
    
    res.json({
      success: true,
      transcript,
      data: results
    });
  } catch (error) {
    res.status(500).json({ success: false, message: error.message });
  }
});

module.exports = router;
```

#### 3. AI Service Integration
```javascript
// services/aiService.js
const { GoogleGenerativeAI } = require('@google/generative-ai');

class AIService {
  constructor() {
    this.genAI = new GoogleGenerativeAI(process.env.GEMINI_API_KEY);
    this.model = this.genAI.getGenerativeModel({ model: 'gemini-pro' });
  }

  async processQuery(query, language = 'hi', userContext = {}) {
    try {
      const prompt = `
        You are an AI assistant helping Indian citizens find government schemes.
        
        User Query: "${query}"
        Language: ${language}
        User Context: ${JSON.stringify(userContext)}
        
        Analyze the query and extract:
        1. Intent (search for schemes, check eligibility, get application help)
        2. Scheme categories (scholarship, welfare, employment, etc.)
        3. Target beneficiary (student, farmer, woman, etc.)
        4. Location preferences
        5. Specific requirements mentioned
        
        Respond in JSON format with extracted information.
        If the query is in Hindi, understand it and respond appropriately.
      `;

      const result = await this.model.generateContent(prompt);
      const response = await result.response;
      
      return JSON.parse(response.text());
    } catch (error) {
      console.error('AI processing error:', error);
      return { intent: 'search', categories: [], error: error.message };
    }
  }

  async simplifyText(text, targetLanguage = 'hi', readingLevel = 'simple') {
    try {
      const prompt = `
        Simplify this government scheme text for common citizens:
        
        Original Text: "${text}"
        Target Language: ${targetLanguage}
        Reading Level: ${readingLevel}
        
        Make it:
        - Easy to understand for people with basic education
        - Use simple words in ${targetLanguage}
        - Keep all important information
        - Make it culturally appropriate for Indian context
        
        Return only the simplified text.
      `;

      const result = await this.model.generateContent(prompt);
      const response = await result.response;
      
      return response.text();
    } catch (error) {
      console.error('Text simplification error:', error);
      return text; // Return original text if simplification fails
    }
  }

  async generateGuidance(userAction, context = {}) {
    try {
      const prompt = `
        Generate step-by-step guidance for a user trying to: ${userAction}
        
        Context: ${JSON.stringify(context)}
        
        Provide guidance in Hindi that is:
        - Simple and easy to follow
        - Specific to Indian government processes
        - Includes common pitfalls to avoid
        - Mentions required documents
        
        Format as numbered steps.
      `;

      const result = await this.model.generateContent(prompt);
      const response = await result.response;
      
      return response.text();
    } catch (error) {
      console.error('Guidance generation error:', error);
      return 'मार्गदर्शन उपलब्ध नहीं है। कृपया बाद में पुनः प्रयास करें।';
    }
  }
}

module.exports = new AIService();
```

## User Interface Design (Bootstrap + Custom CSS)

### Responsive Layout Structure
```html
<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>सरकारी योजना खोजक</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <link href="./styles/custom.css" rel="stylesheet">
</head>
<body>
    <!-- Navigation -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-primary">
        <div class="container">
            <a class="navbar-brand" href="/">
                <img src="/logo.png" alt="Logo" height="40">
                योजना खोजक
            </a>
            
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav me-auto">
                    <li class="nav-item">
                        <a class="nav-link" href="/">होम</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="/search">खोजें</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="/categories">श्रेणियां</a>
                    </li>
                </ul>
                
                <div class="navbar-nav">
                    <div class="nav-item dropdown">
                        <a class="nav-link dropdown-toggle" href="#" role="button" data-bs-toggle="dropdown">
                            भाषा
                        </a>
                        <ul class="dropdown-menu">
                            <li><a class="dropdown-item" href="#" data-lang="hi">हिंदी</a></li>
                            <li><a class="dropdown-item" href="#" data-lang="en">English</a></li>
                            <li><a class="dropdown-item" href="#" data-lang="ta">தமிழ்</a></li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </nav>

    <!-- Main Content -->
    <main class="container-fluid">
        <div id="root"></div>
    </main>

    <!-- Footer -->
    <footer class="bg-dark text-light py-4 mt-5">
        <div class="container">
            <div class="row">
                <div class="col-md-6">
                    <h5>सरकारी योजना खोजक</h5>
                    <p>सभी सरकारी योजनाओं की जानकारी एक ही जगह</p>
                </div>
                <div class="col-md-6">
                    <h6>संपर्क</h6>
                    <p>हेल्पलाइन: 1800-XXX-XXXX</p>
                    <p>ईमेल: help@yojana-khojak.gov.in</p>
                </div>
            </div>
        </div>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

### Custom CSS for Accessibility and Voice Interface
```css
/* styles/custom.css */

/* Voice Interface Styles */
.voice-btn {
    position: relative;
    transition: all 0.3s ease;
    min-width: 120px;
    min-height: 50px;
}

.voice-btn.listening {
    background: linear-gradient(45deg, #ff6b6b, #ee5a24);
    animation: pulse 1.5s infinite;
}

@keyframes pulse {
    0% { transform: scale(1); }
    50% { transform: scale(1.05); }
    100% { transform: scale(1); }
}

/* Accessibility Enhancements */
.sr-only {
    position: absolute !important;
    width: 1px !important;
    height: 1px !important;
    padding: 0 !important;
    margin: -1px !important;
    overflow: hidden !important;
    clip: rect(0, 0, 0, 0) !important;
    white-space: nowrap !important;
    border: 0 !important;
}

/* High Contrast Mode */
@media (prefers-contrast: high) {
    .card {
        border: 2px solid #000;
    }
    
    .btn-primary {
        background-color: #000;
        border-color: #000;
    }
}

/* Large Text Support */
@media (min-width: 768px) {
    .large-text {
        font-size: 1.25rem;
        line-height: 1.6;
    }
}

/* Mobile-First Responsive Design */
.search-container {
    padding: 2rem 1rem;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    text-align: center;
}

.search-box {
    max-width: 600px;
    margin: 0 auto;
}

.scheme-card {
    transition: transform 0.2s ease, box-shadow 0.2s ease;
    border: none;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.scheme-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 5px 20px rgba(0,0,0,0.15);
}

/* Language-specific fonts */
.hindi-text {
    font-family: 'Noto Sans Devanagari', sans-serif;
}

.tamil-text {
    font-family: 'Noto Sans Tamil', sans-serif;
}

/* Voice feedback animations */
.voice-feedback {
    position: fixed;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    background: rgba(0,0,0,0.8);
    color: white;
    padding: 2rem;
    border-radius: 10px;
    text-align: center;
    z-index: 9999;
}

.listening-animation {
    width: 100px;
    height: 100px;
    border: 3px solid #007bff;
    border-radius: 50%;
    border-top: 3px solid transparent;
    animation: spin 1s linear infinite;
    margin: 0 auto 1rem;
}

@keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
}

/* Eligibility status badges */
.eligibility-badge {
    font-size: 0.875rem;
    padding: 0.375rem 0.75rem;
    border-radius: 20px;
}

/* AI Assistant Styles */
.ai-assistant-toggle {
    box-shadow: 0 4px 15px rgba(0,123,255,0.3);
    animation: float 3s ease-in-out infinite;
}

@keyframes float {
    0%, 100% { transform: translateY(0px); }
    50% { transform: translateY(-10px); }
}

.ai-assistant-window {
    border: none;
    border-radius: 15px;
    overflow: hidden;
}

.messages-container {
    scrollbar-width: thin;
    scrollbar-color: #007bff #f8f9fa;
}

.messages-container::-webkit-scrollbar {
    width: 6px;
}

.messages-container::-webkit-scrollbar-track {
    background: #f8f9fa;
}

.messages-container::-webkit-scrollbar-thumb {
    background: #007bff;
    border-radius: 3px;
}

/* Loading states */
.loading-spinner {
    display: inline-block;
    width: 20px;
    height: 20px;
    border: 3px solid #f3f3f3;
    border-top: 3px solid #007bff;
    border-radius: 50%;
    animation: spin 1s linear infinite;
}

/* Error states */
.error-message {
    background-color: #f8d7da;
    color: #721c24;
    padding: 1rem;
    border-radius: 5px;
    border: 1px solid #f5c6cb;
}

/* Success states */
.success-message {
    background-color: #d4edda;
    color: #155724;
    padding: 1rem;
    border-radius: 5px;
    border: 1px solid #c3e6cb;
}

/* Focus indicators for keyboard navigation */
.btn:focus,
.form-control:focus,
.nav-link:focus {
    outline: 2px solid #007bff;
    outline-offset: 2px;
}

/* Print styles */
@media print {
    .navbar,
    .ai-assistant-toggle,
    .voice-btn {
        display: none !important;
    }
    
    .scheme-card {
        break-inside: avoid;
        box-shadow: none;
        border: 1px solid #000;
    }
}
```

## Implementation Roadmap

### Phase 1: Foundation (Weeks 1-4)
- **Database Setup**: MySQL schema creation and sample data
- **Basic Authentication**: User registration and login
- **Core UI Components**: Header, navigation, basic search
- **API Structure**: Express.js server with basic endpoints

### Phase 2: Search & AI Integration (Weeks 5-8)
- **Text Search**: Full-text search implementation
- **Voice Integration**: Web Speech API implementation
- **AI Service**: Gemini API integration for query processing
- **Basic UI**: Search results and scheme cards

### Phase 3: Advanced Features (Weeks 9-12)
- **Eligibility Checker**: Automated eligibility assessment
- **AI Assistant**: Chat interface and guidance system
- **Multilingual Support**: Translation service integration
- **User Dashboard**: Profile management and saved schemes

### Phase 4: Optimization & Testing (Weeks 13-16)
- **Performance Optimization**: Caching and database indexing
- **Accessibility Testing**: WCAG compliance verification
- **Security Hardening**: Input validation and rate limiting
- **User Testing**: Feedback collection and improvements

### Phase 5: Deployment & Launch (Weeks 17-20)
- **Production Setup**: Server configuration and deployment
- **Monitoring**: Error tracking and performance monitoring
- **Documentation**: User guides and API documentation
- **Launch**: Public release and user onboarding

## Security Considerations

### Data Protection
- **Input Validation**: Sanitize all user inputs to prevent SQL injection
- **Password Security**: bcrypt hashing with salt rounds
- **JWT Security**: Secure token generation and validation
- **HTTPS Enforcement**: SSL/TLS for all communications

### Privacy Compliance
- **Data Minimization**: Collect only necessary user information
- **Consent Management**: Clear privacy policy and user consent
- **Data Retention**: Automatic cleanup of old search logs
- **User Rights**: Data export and deletion capabilities

### API Security
- **Rate Limiting**: Prevent abuse with request throttling
- **CORS Configuration**: Proper cross-origin resource sharing
- **Input Sanitization**: XSS prevention and content filtering
- **Error Handling**: Secure error messages without sensitive data

This comprehensive design document provides a complete blueprint for building an AI-assisted government schemes discovery platform using the specified technology stack (MySQL, HTML, CSS, JS, Bootstrap, React). The design emphasizes accessibility, multilingual support, and voice-first interaction to serve India's diverse population effectively.