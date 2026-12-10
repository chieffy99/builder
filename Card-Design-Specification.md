# 📋 Card Design Specification
**Dashboard Cards Design Specification**

---

## 🎯 Objectives

Create cards that can serve as **web page boxes** and support **card mixing** in the same system, with a flexible structure and complete controls.

---

## 🏗️ Card Structure

### **1. Main components**
```
┌─────────────────────────────────────┐
│  📌 Card Header (fixed height)     │
├─────────────────────────────────────┤
│                                     │
│      📊 Card Body (flexible)       │
│                                     │
├─────────────────────────────────────┤
│  ⚙️ Card Tools (embedded)          │
└─────────────────────────────────────┘
```

### **2. Card Header**
- **Fixed height:** 50px (unchanged when resized)
- **Components:**
  - Card Title
  - Control Buttons
  - Lock Status

### **3. Card Body**
- **Flexible size:** adjusts when expanded or contracted
- **Content:** graphs, tables, text, or external content
- **Proportions:** the interior must not exceed the exterior

### **4. Card Tools**
- **Location:** embedded in the header + Context Menu
- **Types:** primary buttons, secondary buttons, hidden menu

---

## 🎨 Shape and color design

### **1. Basic shape**
```css
.dashboard-card {
    /* Basic dimensions */
    min-width: 300px;
    min-height: 200px;
    max-width: 800px;
    max-height: 600px;
    
    /* Shape */
    border-radius: 12px;
    border: 1px solid var(--border-light);
    
    /* Shadow */
    box-shadow: var(--card-shadow);
    backdrop-filter: blur(10px);
}
```

### **2. Colors and themes**
- **Normal card:** translucent background + soft border
- **Selected card:** accent border + additional shadow
- **Mixed card:** special border + subtle gradient
- **Locked card:** dotted border + lock icon

### **3. Header Design**
```css
.card-header {
    height: 50px; /* Fixed */
    padding: 10px 15px;
    background: linear-gradient(45deg, primary-color, secondary-color);
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.card-title {
    font-size: 1rem;
    font-weight: 500;
    max-width: 60%; /* Prevent excessively long titles */
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}

.card-tools {
    display: flex;
    gap: 8px;
}

.card-tool {
    width: 24px; /* Fixed */
    height: 24px; /* Fixed */
    border-radius: 4px;
    /* Other styles */
}
```

---

## 🔧 Responsive Scaling

### **1. Scaling principles**
- **Exterior ↔ Interior:** similar proportions
- **Prevent:** the interior from exceeding the exterior (difficult to read)
- **Method:** CSS Grid + Flexbox

### **2. Size management**
```css
.card-body {
    flex: 1; /* Fill the remaining space */
    padding: 15px;
    overflow: auto; /* Scroll when content overflows */
    
    /* Flexible grid */
    display: grid;
    grid-template-rows: auto 1fr;
    gap: 10px;
}

/* Minimum and maximum dimensions */
.dashboard-card {
    min-width: 300px;
    min-height: 200px;
    max-width: min(800px, 80vw);
    max-height: min(600px, 80vh);
}
```

### **3. Aspect Ratio scaling**
```css
.card-maintain-ratio {
    aspect-ratio: 16/9; /* Or the desired ratio */
}

.card-content {
    /* Content adjusts to card size */
    width: 100%;
    height: 100%;
    object-fit: contain;
}
```

---

## 🖱️ Tools and controls

### **1. Embedded Tools**

#### **Primary Buttons — displayed in the header**
```html
<div class="card-tools-primary">
    <button class="card-tool" data-action="lock" title="Lock/unlock">🔒</button>
    <button class="card-tool" data-action="settings" title="Settings">⚙️</button>
    <button class="card-tool" data-action="close" title="Close">×</button>
</div>
```

#### **Secondary Buttons — Context Menu**
```html
<div class="context-menu">
    <div class="context-menu-item" data-action="edit">Edit card</div>
    <div class="context-menu-item" data-action="mix">Mix cards</div>
    <div class="context-menu-item" data-action="duplicate">Duplicate</div>
    <div class="context-menu-item" data-action="export">Export</div>
    <div class="context-menu-item" data-action="delete">Delete</div>
</div>
```

### **2. Card Locking System**

#### **Lock states**
- **Normal:** can move, resize, and edit
- **Locked:** cannot move, resize, or edit

#### **State presentation**
```css
/* Locked card */
.card-locked {
    border: 2px dashed #ff6b6b;
    cursor: not-allowed;
    position: relative;
}

.card-locked::before {
    content: "🔒";
    position: absolute;
    top: 5px;
    right: 5px;
    background: rgba(255, 107, 107, 0.9);
    border-radius: 4px;
    padding: 2px 6px;
    font-size: 12px;
    z-index: 10;
}

/* Disable interaction */
.card-locked .card-header {
    pointer-events: none;
}

.card-locked .resize-handle {
    display: none;
}
```

### **3. Resize Handle**
```css
.resize-handle {
    position: absolute;
    bottom: 0;
    right: 0;
    width: 16px;
    height: 16px;
    cursor: nwse-resize;
    background: linear-gradient(135deg, transparent 50%, rgba(255, 255, 255, 0.3) 50%);
    border-bottom-right-radius: 6px;
}

.resize-handle:hover {
    background: linear-gradient(135deg, transparent 50%, rgba(255, 255, 255, 0.5) 50%);
}
```

---

## 💬 Tooltip and information display

### **1. Tooltip principles**
- **Size:** auto-sizing according to content (`fit-content`)
- **Padding:** 3-5% of font size
- **Appearance:** 400ms delay after the mouse stops
- **Disappearance:** immediately when the mouse moves

### **2. Tooltip design**
```css
.tooltip {
    position: absolute;
    background: rgba(0, 0, 0, 0.9);
    color: white;
    padding: calc(var(--font-size) * 0.05); /* 5% of font size */
    border-radius: 6px;
    font-size: 0.9rem;
    white-space: nowrap;
    z-index: 9999;
    
    /* Show/hide */
    opacity: 0;
    visibility: hidden;
    pointer-events: none;
    transition: opacity 0.2s ease;
}

.tooltip.show {
    opacity: 1;
    visibility: visible;
}
```

### **3. JavaScript for Tooltip**
```javascript
class TooltipManager {
    constructor() {
        this.tooltipTimer = null;
        this.currentTooltip = null;
    }
    
    showTooltip(element, text, delay = 400) {
        this.hideTooltip(); // Hide the previous tooltip
        
        element.addEventListener('mouseenter', (e) => {
            this.tooltipTimer = setTimeout(() => {
                this.createTooltip(e.target, text, e.clientX, e.clientY);
            }, delay);
        });
        
        element.addEventListener('mousemove', () => {
            this.hideTooltip();
        });
        
        element.addEventListener('mouseleave', () => {
            this.hideTooltip();
        });
    }
    
    createTooltip(element, text, x, y) {
        const tooltip = document.createElement('div');
        tooltip.className = 'tooltip';
        tooltip.textContent = text;
        
        document.body.appendChild(tooltip);
        
        // Calculate position
        const rect = tooltip.getBoundingClientRect();
        const posX = Math.min(x + 10, window.innerWidth - rect.width - 10);
        const posY = Math.max(y - rect.height - 10, 10);
        
        tooltip.style.left = posX + 'px';
        tooltip.style.top = posY + 'px';
        tooltip.classList.add('show');
        
        this.currentTooltip = tooltip;
    }
    
    hideTooltip() {
        clearTimeout(this.tooltipTimer);
        
        if (this.currentTooltip) {
            this.currentTooltip.remove();
            this.currentTooltip = null;
        }
    }
}
```

---

## 📊 External data import

### **1. Content Import system**
- **Sources:** HTML from other websites, JSON, API
- **Processing:** extract content + required scripts
- **Protection:** Sanitize + Prefix ID

### **2. Content Adapter Pattern**
```javascript
class ContentAdapter {
    constructor(cardId) {
        this.cardId = cardId;
        this.prefix = `card-${cardId}-`;
    }
    
    importHTML(htmlContent) {
        // Add an ID prefix
        const processedHTML = htmlContent.replace(
            /id="([^"]+)"/g, 
            `id="${this.prefix}$1"`
        );
        
        // Extract only relevant content
        const parser = new DOMParser();
        const doc = parser.parseFromString(processedHTML, 'text/html');
        
        // Retain only necessary content and scripts
        const essentials = doc.querySelectorAll('.content, .data, script[data-essential="true"]');
        
        return Array.from(essentials).map(el => el.outerHTML).join('');
    }
    
    searchAndImport(keyword) {
        // Find content by search term
        return fetch(`/api/search?q=${keyword}`)
            .then(response => response.json())
            .then(results => {
                return results.map(item => ({
                    title: item.title,
                    content: this.importHTML(item.content),
                    metadata: item.metadata
                }));
            });
    }
}
```

### **3. Theme and style management**
```css
/* System theme — applied to imported content */
.card-imported-content {
    /* Reset styles */
    font-family: inherit;
    color: inherit;
    
    /* Adapt to card theme */
    background: transparent;
    border: none;
}

/* Disable conflicting styles */
.card-imported-content * {
    max-width: 100% !important;
    overflow-wrap: break-word;
}

/* Hide unwanted elements */
.card-imported-content .menu,
.card-imported-content .navigation,
.card-imported-content .footer {
    display: none !important;
}
```

---

## 🔄 Compatibility with card mixing

### **1. Data Attributes for mixing**
```html
<div class="dashboard-card" 
     data-card-id="card-001"
     data-card-type="chart"
     data-card-value="100"
     data-mixable="true">
    <!-- Card content -->
</div>
```

### **2. Structure supporting mixing**
```css
/* Cards eligible for mixing */
.card-mixable {
    border: 1px solid rgba(107, 138, 253, 0.3);
}

.card-mixable:hover {
    border-color: var(--accent-primary);
    box-shadow: 0 0 15px rgba(107, 138, 253, 0.3);
}

/* Cards selected for mixing */
.card-selected-for-mix {
    border: 2px solid var(--accent-primary);
    box-shadow: 0 0 20px rgba(107, 138, 253, 0.5);
    transform: scale(1.02);
}

/* Mixed card */
.card-mixed {
    border: 2px solid #4caf50;
    background: linear-gradient(135deg, var(--bg-card), rgba(76, 175, 80, 0.1));
}
```

---

## 🎮 Mouse Control Integration

### **1. Data Attributes for Mouse Control**
```html
<div class="dashboard-card" 
     data-mouse-role="draggable-card"
     data-mouse-context="card-menu"
     data-mouse-hover="card-tooltip">
    
    <div class="card-header" data-mouse-role="drag-handle">
        <h3 class="card-title">Card Title</h3>
        <div class="card-tools">
            <button data-mouse-role="lock-toggle">🔒</button>
            <button data-mouse-role="card-close">×</button>
        </div>
    </div>
    
    <div class="card-body" data-mouse-role="content-area">
        <!-- Content -->
    </div>
    
    <div class="resize-handle" data-mouse-role="resize-handle"></div>
</div>
```

### **2. Mouse Behavior Definition**
```javascript
const cardMouseBehaviors = {
    'draggable-card': {
        cursor: 'move',
        actions: {
            mousedown: 'startDrag',
            mousemove: 'continueDrag',
            mouseup: 'endDrag'
        }
    },
    
    'lock-toggle': {
        cursor: 'pointer',
        actions: {
            click: 'toggleLock'
        }
    },
    
    'resize-handle': {
        cursor: 'nwse-resize',
        actions: {
            mousedown: 'startResize',
            mousemove: 'continueResize',
            mouseup: 'endResize'
        }
    }
};
```

---

## 📱 Responsive Design

### **1. Adapting to screen size**
```css
/* Desktop */
@media (min-width: 1024px) {
    .dashboard-card {
        min-width: 350px;
        min-height: 250px;
    }
}

/* Tablet */
@media (max-width: 1023px) and (min-width: 768px) {
    .dashboard-card {
        min-width: 300px;
        min-height: 200px;
    }
    
    .card-tools {
        gap: 6px;
    }
    
    .card-tool {
        width: 22px;
        height: 22px;
    }
}

/* Mobile */
@media (max-width: 767px) {
    .dashboard-card {
        min-width: 280px;
        min-height: 180px;
        max-width: calc(100vw - 20px);
    }
    
    .card-header {
        height: 44px;
        padding: 8px 12px;
    }
    
    .card-title {
        font-size: 0.9rem;
    }
    
    .card-tool {
        width: 20px;
        height: 20px;
    }
}
```

---

## 🚀 Implementation

### **1. HTML Template**
```html
<!-- Base Card Template -->
<div class="dashboard-card" data-card-id="" data-mouse-role="draggable-card">
    <div class="card-header" data-mouse-role="drag-handle">
        <h3 class="card-title"></h3>
        <div class="card-tools">
            <button class="card-tool" data-action="lock" data-mouse-role="lock-toggle">🔒</button>
            <button class="card-tool" data-action="settings">⚙️</button>
            <button class="card-tool" data-action="close" data-mouse-role="card-close">×</button>
        </div>
    </div>
    
    <div class="card-body" data-mouse-role="content-area">
        <!-- Dynamic Content -->
    </div>
    
    <div class="resize-handle" data-mouse-role="resize-handle"></div>
</div>
```

### **2. JavaScript Card Factory**
```javascript
class CardFactory {
    static createCard(options = {}) {
        const {
            id = `card-${Date.now()}`,
            title = 'New Card',
            content = '',
            type = 'default',
            mixable = true,
            locked = false
        } = options;
        
        const card = document.createElement('div');
        card.className = `dashboard-card card-${type}`;
        card.setAttribute('data-card-id', id);
        card.setAttribute('data-card-type', type);
        card.setAttribute('data-mixable', mixable);
        card.setAttribute('data-mouse-role', 'draggable-card');
        
        if (locked) {
            card.classList.add('card-locked');
        }
        
        card.innerHTML = `
            <div class="card-header" data-mouse-role="drag-handle">
                <h3 class="card-title">${title}</h3>
                <div class="card-tools">
                    <button class="card-tool" data-action="lock" data-mouse-role="lock-toggle">
                        ${locked ? '🔓' : '🔒'}
                    </button>
                    <button class="card-tool" data-action="settings">⚙️</button>
                    <button class="card-tool" data-action="close" data-mouse-role="card-close">×</button>
                </div>
            </div>
            <div class="card-body" data-mouse-role="content-area">
                ${content}
            </div>
            <div class="resize-handle" data-mouse-role="resize-handle"></div>
        `;
        
        return card;
    }
}
```

---

## 📋 Development checklist

### **Phase 1: Basic cards**
- [ ] Create the HTML Template structure
- [ ] Write CSS for shapes and themes
- [ ] Resize and responsive system
- [ ] Basic controls (close, settings)

### **Phase 2: Locking and tools**
- [ ] Card lock/unlock system
- [ ] Context Menu and additional tools
- [ ] Smart Tooltip system
- [ ] Card state management

### **Phase 3: Content import**
- [ ] Content Adapter System
- [ ] HTML Sanitization
- [ ] ID Prefixing System
- [ ] Search and Import API

### **Phase 4: Compatibility**
- [ ] Integration with Mouse Control
- [ ] Support for card mixing
- [ ] Data Attributes and Metadata
- [ ] Performance Optimization

---

## 💾 Data I/O Management System

### **1. Data management principles**

#### **Input Data Sources**
- **Static Data:** uploaded JSON, CSV, XML
- **Dynamic Data:** API calls, Real-time streams, Database queries
- **User Input:** data forms, direct edits
- **External Content:** imports from other websites
- **Mixed Data:** data from card mixing

#### **Output Data Types**
- **Visual Output:** graphs, tables, reports
- **Processed Data:** computed data
- **Export Formats:** JSON, CSV, PDF, Image
- **Share Data:** links, Embed code, API endpoint

### **2. Card Data Schema**

#### **Base Card Data Structure**
```javascript
const CardDataSchema = {
    // Card Metadata
    id: 'card-001',
    type: 'chart|table|text|mixed',
    title: 'Card Title',
    description: 'Card Description',
    tags: ['tag1', 'tag2'],
    
    // Data Configuration
    dataConfig: {
        source: 'api|file|manual|mixed',
        sourceUrl: 'https://api.example.com/data',
        refreshInterval: 300000, // 5 minutes
        lastUpdated: '2025-01-15T10:30:00Z',
        
        // Data transformation
        transforms: [
            {
                type: 'filter',
                condition: 'value > 100'
            },
            {
                type: 'aggregate',
                method: 'sum',
                groupBy: 'category'
            }
        ]
    },
    
    // Input Data
    inputData: {
        raw: [], // Raw data
        processed: [], // Processed data
        schema: {}, // Data structure
        validation: {} // Validation rules
    },
    
    // Output Configuration
    outputConfig: {
        format: 'chart|table|text',
        options: {
            chartType: 'line|bar|pie',
            colors: ['#ff0000', '#00ff00'],
            responsive: true
        }
    },
    
    // Sharing & Export
    sharing: {
        isPublic: false,
        shareId: 'unique-share-id',
        permissions: ['view', 'edit', 'export'],
        collaborators: ['user1@email.com']
    },
    
    // Mixed Card Information
    mixInfo: {
        isMixed: false,
        parentCards: [], // Source cards
        mixFormula: '', // Mixing formula
        mixType: 'sum|avg|ratio|custom'
    },
    
    // System Data
    system: {
        createdAt: '2025-01-15T10:00:00Z',
        updatedAt: '2025-01-15T10:30:00Z',
        version: '1.0.0',
        locked: false
    }
};
```

### **3. Input Data Management system**

#### **Data Input Types**
```javascript
class DataInputManager {
    constructor(cardId) {
        this.cardId = cardId;
        this.inputSources = new Map();
    }
    
    // File upload
    async uploadFile(file, options = {}) {
        const {
            format = 'auto', // csv, json, xlsx
            encoding = 'utf-8',
            delimiter = ',',
            hasHeader = true
        } = options;
        
        try {
            const data = await this.parseFile(file, format);
            return this.processInputData(data, {
                source: 'file',
                filename: file.name,
                size: file.size,
                format: format
            });
        } catch (error) {
            throw new Error(`File upload failed: ${error.message}`);
        }
    }
    
    // API connection
    async connectAPI(config) {
        const {
            url,
            method = 'GET',
            headers = {},
            auth = null,
            refreshInterval = 300000,
            transform = null
        } = config;
        
        const sourceId = `api-${Date.now()}`;
        
        this.inputSources.set(sourceId, {
            type: 'api',
            config: config,
            lastFetch: null,
            data: null,
            status: 'connected'
        });
        
        // Start data retrieval
        return this.fetchAPIData(sourceId);
    }
    
    // Manual data entry
    setupManualInput(schema) {
        return {
            type: 'manual',
            schema: schema,
            data: [],
            addRow: (rowData) => this.addManualRow(rowData),
            editRow: (index, rowData) => this.editManualRow(index, rowData),
            deleteRow: (index) => this.deleteManualRow(index),
            validate: () => this.validateManualData()
        };
    }
    
    // Receive data from other cards
    connectToCard(sourceCardId, dataPath = '') {
        const sourceCard = CardRegistry.get(sourceCardId);
        if (!sourceCard) {
            throw new Error(`Source card ${sourceCardId} not found`);
        }
        
        return {
            type: 'card-link',
            sourceCardId: sourceCardId,
            dataPath: dataPath,
            getData: () => this.getLinkedCardData(sourceCardId, dataPath),
            onSourceUpdate: (callback) => this.subscribeToSourceUpdates(sourceCardId, callback)
        };
    }
}
```

#### **Data Transformation Pipeline**
```javascript
class DataTransformPipeline {
    constructor() {
        this.transforms = [];
    }
    
    // Add a data transformation
    addTransform(type, config) {
        const transform = {
            id: `transform-${Date.now()}`,
            type: type,
            config: config,
            enabled: true
        };
        
        this.transforms.push(transform);
        return transform.id;
    }
    
    // Process data
    async process(inputData) {
        let data = [...inputData];
        
        for (const transform of this.transforms.filter(t => t.enabled)) {
            try {
                data = await this.applyTransform(data, transform);
            } catch (error) {
                console.error(`Transform ${transform.type} failed:`, error);
                // Decide whether to skip or stop
                if (transform.config.required) {
                    throw error;
                }
            }
        }
        
        return data;
    }
    
    // Data transformation types
    async applyTransform(data, transform) {
        switch (transform.type) {
            case 'filter':
                return this.filterData(data, transform.config);
            
            case 'sort':
                return this.sortData(data, transform.config);
            
            case 'aggregate':
                return this.aggregateData(data, transform.config);
            
            case 'join':
                return this.joinData(data, transform.config);
            
            case 'calculate':
                return this.calculateFields(data, transform.config);
            
            case 'format':
                return this.formatData(data, transform.config);
            
            default:
                throw new Error(`Unknown transform type: ${transform.type}`);
        }
    }
    
    // Data transformation example
    filterData(data, config) {
        const { field, operator, value } = config;
        
        return data.filter(row => {
            const cellValue = row[field];
            
            switch (operator) {
                case '>': return cellValue > value;
                case '<': return cellValue < value;
                case '=': return cellValue === value;
                case '!=': return cellValue !== value;
                case 'contains': return String(cellValue).includes(value);
                case 'startsWith': return String(cellValue).startsWith(value);
                default: return true;
            }
        });
    }
    
    aggregateData(data, config) {
        const { groupBy, aggregations } = config;
        const grouped = new Map();
        
        // Group data
        data.forEach(row => {
            const groupKey = groupBy.map(field => row[field]).join('|');
            
            if (!grouped.has(groupKey)) {
                grouped.set(groupKey, []);
            }
            grouped.get(groupKey).push(row);
        });
        
        // Compute aggregate values
        return Array.from(grouped.entries()).map(([groupKey, rows]) => {
            const result = {};
            
            // Retain groupBy field values
            groupBy.forEach((field, index) => {
                result[field] = groupKey.split('|')[index];
            });
            
            // Compute aggregations
            aggregations.forEach(({ field, method, alias }) => {
                const values = rows.map(row => parseFloat(row[field]) || 0);
                
                switch (method) {
                    case 'sum':
                        result[alias || `${field}_sum`] = values.reduce((a, b) => a + b, 0);
                        break;
                    case 'avg':
                        result[alias || `${field}_avg`] = values.reduce((a, b) => a + b, 0) / values.length;
                        break;
                    case 'min':
                        result[alias || `${field}_min`] = Math.min(...values);
                        break;
                    case 'max':
                        result[alias || `${field}_max`] = Math.max(...values);
                        break;
                    case 'count':
                        result[alias || `${field}_count`] = values.length;
                        break;
                }
            });
            
            return result;
        });
    }
}
```

### **4. Output Data Management system**

#### **Output Formats & Export**
```javascript
class DataOutputManager {
    constructor(cardId) {
        this.cardId = cardId;
        this.outputFormats = new Map();
    }
    
    // Export data as JSON
    exportJSON(data, options = {}) {
        const {
            pretty = true,
            includeMetadata = false
        } = options;
        
        const exportData = {
            cardId: this.cardId,
            exportedAt: new Date().toISOString(),
            data: data
        };
        
        if (includeMetadata) {
            exportData.metadata = this.getCardMetadata();
        }
        
        return pretty ? 
            JSON.stringify(exportData, null, 2) : 
            JSON.stringify(exportData);
    }
    
    // Export as CSV
    exportCSV(data, options = {}) {
        const {
            delimiter = ',',
            includeHeaders = true,
            encoding = 'utf-8'
        } = options;
        
        if (!Array.isArray(data) || data.length === 0) {
            return '';
        }
        
        const headers = Object.keys(data[0]);
        let csv = '';
        
        if (includeHeaders) {
            csv += headers.join(delimiter) + '\n';
        }
        
        data.forEach(row => {
            const values = headers.map(header => {
                const value = row[header];
                // Escape values containing delimiters or quotes
                if (String(value).includes(delimiter) || String(value).includes('"')) {
                    return `"${String(value).replace(/"/g, '""')}"`;
                }
                return value;
            });
            csv += values.join(delimiter) + '\n';
        });
        
        return csv;
    }
    
    // Export as an image
    async exportImage(format = 'png', options = {}) {
        const {
            width = 800,
            height = 600,
            quality = 0.9,
            backgroundColor = '#ffffff'
        } = options;
        
        const canvas = await this.renderToCanvas(width, height, backgroundColor);
        
        return new Promise((resolve) => {
            canvas.toBlob(resolve, `image/${format}`, quality);
        });
    }
    
    // Create an API endpoint for data
    createAPIEndpoint(config = {}) {
        const {
            format = 'json',
            refreshRate = 300000,
            authentication = false,
            cors = true
        } = config;
        
        const endpointId = `endpoint-${this.cardId}-${Date.now()}`;
        
        const endpoint = {
            id: endpointId,
            url: `/api/cards/${this.cardId}/data`,
            method: 'GET',
            format: format,
            config: config,
            
            // Statistics
            stats: {
                accessCount: 0,
                lastAccessed: null,
                avgResponseTime: 0
            }
        };
        
        // Register endpoint
        APIEndpointRegistry.register(endpointId, endpoint);
        
        return endpoint;
    }
}
```

### **5. Sharing and Collaboration system**

#### **Card Sharing System**
```javascript
class CardSharingManager {
    constructor(cardId) {
        this.cardId = cardId;
    }
    
    // Create a sharing link
    createShareLink(options = {}) {
        const {
            permissions = ['view'],
            expiry = null,
            password = null,
            allowDownload = true
        } = options;
        
        const shareId = this.generateShareId();
        
        const shareConfig = {
            shareId: shareId,
            cardId: this.cardId,
            permissions: permissions,
            expiry: expiry,
            password: password,
            allowDownload: allowDownload,
            createdAt: new Date().toISOString(),
            accessCount: 0,
            lastAccessed: null
        };
        
        // Save sharing settings
        ShareRegistry.set(shareId, shareConfig);
        
        return {
            shareId: shareId,
            url: `${window.location.origin}/shared/${shareId}`,
            qrCode: this.generateQRCode(shareId),
            embedCode: this.generateEmbedCode(shareId)
        };
    }
    
    // Create embed code
    generateEmbedCode(shareId, options = {}) {
        const {
            width = 600,
            height = 400,
            responsive = true,
            theme = 'light'
        } = options;
        
        const embedUrl = `${window.location.origin}/embed/${shareId}`;
        
        if (responsive) {
            return `<div style="position: relative; width: 100%; height: 0; padding-bottom: ${(height/width*100).toFixed(2)}%;">
    <iframe src="${embedUrl}?theme=${theme}" 
            style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: none;"
            allowfullscreen></iframe>
</div>`;
        } else {
            return `<iframe src="${embedUrl}?theme=${theme}" 
        width="${width}" 
        height="${height}" 
        style="border: none;"
        allowfullscreen></iframe>`;
        }
    }
    
    // Manage access permissions
    setPermissions(shareId, userId, permissions) {
        const share = ShareRegistry.get(shareId);
        if (!share) {
            throw new Error('Share not found');
        }
        
        if (!share.collaborators) {
            share.collaborators = new Map();
        }
        
        share.collaborators.set(userId, {
            permissions: permissions,
            addedAt: new Date().toISOString(),
            addedBy: this.getCurrentUserId()
        });
        
        ShareRegistry.set(shareId, share);
    }
}
```

### **6. Mixed Cards Data Management system**

#### **Data Mixing Strategies**
```javascript
class MixedCardDataManager {
    constructor() {
        this.mixingStrategies = new Map();
        this.initializeStrategies();
    }
    
    initializeStrategies() {
        // Sum aggregation
        this.mixingStrategies.set('sum', {
            name: 'Sum',
            description: 'Sum data values from all cards',
            apply: (datasets) => this.sumStrategy(datasets),
            requirements: ['numeric-data']
        });
        
        // Average aggregation
        this.mixingStrategies.set('average', {
            name: 'Average',
            description: 'Calculate the average across all cards',
            apply: (datasets) => this.averageStrategy(datasets),
            requirements: ['numeric-data']
        });
        
        // Merge aggregation
        this.mixingStrategies.set('merge', {
            name: 'Merge',
            description: 'Merge data tables by key fields',
            apply: (datasets, config) => this.mergeStrategy(datasets, config),
            requirements: ['table-data', 'common-fields']
        });
        
        // Compare aggregation
        this.mixingStrategies.set('compare', {
            name: 'Compare',
            description: 'Display side-by-side data comparisons',
            apply: (datasets) => this.compareStrategy(datasets),
            requirements: ['compatible-structure']
        });
    }
    
    // Mix card data
    async mixCardData(sourceCardIds, strategy, config = {}) {
        // Retrieve data from source cards
        const datasets = await Promise.all(
            sourceCardIds.map(cardId => this.getCardData(cardId))
        );
        
        // Verify compatibility
        this.validateDataCompatibility(datasets, strategy);
        
        // Apply the mixing strategy
        const mixingFunction = this.mixingStrategies.get(strategy);
        if (!mixingFunction) {
            throw new Error(`Unknown mixing strategy: ${strategy}`);
        }
        
        const result = await mixingFunction.apply(datasets, config);
        
        // Create metadata for the mixed card
        const metadata = {
            sourceCards: sourceCardIds,
            strategy: strategy,
            config: config,
            mixedAt: new Date().toISOString(),
            dataHash: this.calculateDataHash(result)
        };
        
        return {
            data: result,
            metadata: metadata,
            formula: this.generateFormula(sourceCardIds, strategy, config)
        };
    }
    
    // Sum aggregation strategy
    sumStrategy(datasets) {
        // Find matching data structures
        const commonStructure = this.findCommonStructure(datasets);
        
        return commonStructure.map(fieldConfig => {
            const { field, type } = fieldConfig;
            
            if (type === 'numeric') {
                // Sum numeric values
                const sum = datasets.reduce((total, dataset) => {
                    const value = this.getFieldValue(dataset, field);
                    return total + (parseFloat(value) || 0);
                }, 0);
                
                return { field, value: sum, type: 'calculated' };
            } else {
                // For other data types, use the first card's value
                return { 
                    field, 
                    value: this.getFieldValue(datasets[0], field), 
                    type: 'inherited' 
                };
            }
        });
    }
    
    // Merge aggregation strategy
    mergeStrategy(datasets, config) {
        const { joinType = 'inner', keyFields = [] } = config;
        
        if (keyFields.length === 0) {
            throw new Error('Key fields required for merge strategy');
        }
        
        // Start with the first dataset
        let result = [...datasets[0]];
        
        // Mix datasets one at a time
        for (let i = 1; i < datasets.length; i++) {
            result = this.joinDatasets(result, datasets[i], keyFields, joinType);
        }
        
        return result;
    }
    
    // Join data
    joinDatasets(left, right, keyFields, joinType) {
        const result = [];
        
        if (joinType === 'inner') {
            left.forEach(leftRow => {
                const matches = right.filter(rightRow =>
                    keyFields.every(field => leftRow[field] === rightRow[field])
                );
                
                matches.forEach(rightRow => {
                    result.push({ ...leftRow, ...rightRow });
                });
            });
        }
        // Add other joinType values as needed
        
        return result;
    }
}
```

### **7. Real-time Data and Node Communication system**

#### **Node-like Communication System**
```javascript
class CardNodeSystem {
    constructor() {
        this.nodes = new Map(); // All cards
        this.connections = new Map(); // Connections between cards
        this.dataFlows = new Map(); // Data flow
    }
    
    // Register a card as a node
    registerNode(cardId, config = {}) {
        const node = {
            id: cardId,
            type: config.type || 'data-processor',
            inputs: new Map(),
            outputs: new Map(),
            processors: [],
            
            // Event handlers
            onDataReceived: null,
            onDataProcessed: null,
            onDataOutput: null
        };
        
        this.nodes.set(cardId, node);
        return node;
    }
    
    // Connect cards (output -> input)
    connectCards(fromCardId, toCardId, config = {}) {
        const {
            outputPort = 'default',
            inputPort = 'default',
            transform = null,
            filter = null
        } = config;
        
        const connectionId = `${fromCardId}->${toCardId}`;
        
        const connection = {
            id: connectionId,
            from: { cardId: fromCardId, port: outputPort },
            to: { cardId: toCardId, port: inputPort },
            transform: transform,
            filter: filter,
            active: true,
            
            // Statistics
            stats: {
                messagesCount: 0,
                lastMessage: null,
                avgProcessingTime: 0
            }
        };
        
        this.connections.set(connectionId, connection);
        
        // Update node connections
        const fromNode = this.nodes.get(fromCardId);
        const toNode = this.nodes.get(toCardId);
        
        if (fromNode) {
            fromNode.outputs.set(outputPort, connectionId);
        }
        
        if (toNode) {
            toNode.inputs.set(inputPort, connectionId);
        }
    }
    
    // Send data through a connection
    async sendData(fromCardId, data, port = 'default') {
        const fromNode = this.nodes.get(fromCardId);
        if (!fromNode) {
            throw new Error(`Node ${fromCardId} not found`);
        }
        
        const connectionId = fromNode.outputs.get(port);
        if (!connectionId) {
            console.warn(`No output connection on port ${port} for card ${fromCardId}`);
            return;
        }
        
        const connection = this.connections.get(connectionId);
        if (!connection || !connection.active) {
            return;
        }
        
        // Process data according to connection config
        let processedData = data;
        
        // Apply filter if present
        if (connection.filter) {
            processedData = await this.applyFilter(processedData, connection.filter);
        }
        
        // Apply transform if present
        if (connection.transform) {
            processedData = await this.applyTransform(processedData, connection.transform);
        }
        
        // Send data to the destination node
        const toNode = this.nodes.get(connection.to.cardId);
        if (toNode && toNode.onDataReceived) {
            await toNode.onDataReceived(processedData, connection.to.port);
        }
        
        // Update statistics
        connection.stats.messagesCount++;
        connection.stats.lastMessage = new Date().toISOString();
        
        // Trigger events
        this.emit('dataFlow', {
            connection: connectionId,
            data: processedData,
            timestamp: new Date().toISOString()
        });
    }
    
    // Real-time data streaming
    setupDataStream(cardId, config = {}) {
        const {
            source,
            interval = 5000,
            transform = null
        } = config;
        
        const streamId = `stream-${cardId}-${Date.now()}`;
        
        const stream = {
            id: streamId,
            cardId: cardId,
            source: source,
            interval: interval,
            active: false,
            lastData: null,
            
            start: () => this.startStream(streamId),
            stop: () => this.stopStream(streamId),
            pause: () => this.pauseStream(streamId)
        };
        
        this.dataFlows.set(streamId, stream);
        return stream;
    }
    
    async startStream(streamId) {
        const stream = this.dataFlows.get(streamId);
        if (!stream) return;
        
        stream.active = true;
        
        const fetchData = async () => {
            if (!stream.active) return;
            
            try {
                // Retrieve data from source
                const data = await this.fetchStreamData(stream.source);
                
                // Send data to the card
                await this.sendData(stream.cardId, data);
                
                stream.lastData = data;
                
                // Schedule next fetch
                setTimeout(fetchData, stream.interval);
                
            } catch (error) {
                console.error(`Stream ${streamId} error:`, error);
                
                // Retry or stop the stream according to settings
                if (stream.retryCount < 3) {
                    stream.retryCount = (stream.retryCount || 0) + 1;
                    setTimeout(fetchData, stream.interval * 2); // Increase delay
                } else {
                    this.stopStream(streamId);
                }
            }
        };
        
        // Start stream
        fetchData();
    }
}
```

### **8. Saving and storing data**

#### **Data Storage Strategy**
```javascript
class CardDataStorage {
    constructor() {
        this.storageBackends = {
            local: new LocalStorageBackend(),
            indexeddb: new IndexedDBBackend(),
            api: new APIStorageBackend(),
            cloud: new CloudStorageBackend()
        };
        
        this.defaultBackend = 'indexeddb';
    }
    
    // Save card data
    async saveCard(cardData, options = {}) {
        const {
            backend = this.defaultBackend,
            compress = true,
            backup = true
        } = options;
        
        try {
            // Prepare data for saving
            const saveData = {
                ...cardData,
                savedAt: new Date().toISOString(),
                version: this.incrementVersion(cardData.version || '1.0.0')
            };
            
            // Compress data if requested
            if (compress && saveData.inputData.raw.length > 1000) {
                saveData.inputData.raw = await this.compressData(saveData.inputData.raw);
                saveData.compressed = true;
            }
            
            // Save the main data
            await this.storageBackends[backend].save(saveData.id, saveData);
            
            // Create a backup if requested
            if (backup) {
                await this.createBackup(saveData);
            }
            
            return {
                success: true,
                cardId: saveData.id,
                version: saveData.version,
                savedAt: saveData.savedAt
            };
            
        } catch (error) {
            console.error('Save card failed:', error);
            throw error;
        }
    }
    
    // Load card data
    async loadCard(cardId, options = {}) {
        const {
            backend = this.defaultBackend,
            version = 'latest'
        } = options;
        
        try {
            let cardData = await this.storageBackends[backend].load(cardId);
            
            // Load the specified version if provided
            if (version !== 'latest') {
                cardData = await this.loadSpecificVersion(cardId, version);
            }
            
            // Decompress data if compressed
            if (cardData.compressed) {
                cardData.inputData.raw = await this.decompressData(cardData.inputData.raw);
            }
            
            return cardData;
            
        } catch (error) {
            console.error('Load card failed:', error);
            throw error;
        }
    }
    
    // Version Control system
    async createSnapshot(cardId, description = '') {
        const cardData = await this.loadCard(cardId);
        
        const snapshot = {
            id: `${cardId}-snapshot-${Date.now()}`,
            parentCardId: cardId,
            description: description,
            data: cardData,
            createdAt: new Date().toISOString()
        };
        
        await this.storageBackends[this.defaultBackend].save(
            `snapshots:${snapshot.id}`, 
            snapshot
        );
        
        return snapshot;
    }
    
    // Export/Import cards
    async exportCard(cardId, format = 'json') {
        const cardData = await this.loadCard(cardId);
        
        const exportData = {
            cardData: cardData,
            exportedAt: new Date().toISOString(),
            exportFormat: format,
            version: '1.0.0'
        };
        
        switch (format) {
            case 'json':
                return JSON.stringify(exportData, null, 2);
            
            case 'zip':
                return await this.createZipExport(exportData);
            
            case 'package':
                return await this.createPackageExport(exportData);
            
            default:
                throw new Error(`Unsupported export format: ${format}`);
        }
    }
    
    async importCard(importData, format = 'json') {
        let cardData;
        
        switch (format) {
            case 'json':
                const parsed = JSON.parse(importData);
                cardData = parsed.cardData;
                break;
            
            case 'zip':
                cardData = await this.extractZipImport(importData);
                break;
            
            default:
                throw new Error(`Unsupported import format: ${format}`);
        }
        
        // Create a new ID or use the existing ID
        const newCardId = `card-${Date.now()}`;
        cardData.id = newCardId;
        cardData.importedAt = new Date().toISOString();
        
        await this.saveCard(cardData);
        
        return newCardId;
    }
}
```

---

## 🔄 Data Flow Diagram

```
[External Data] → [Input Manager] → [Transform Pipeline] → [Card Processing] → [Output Manager] → [Export/Share]
       ↑                ↓                      ↓                    ↓                ↓
[API Sources]    [Data Storage]         [Mix Processing]    [Node System]    [Real-time Stream]
       ↑                ↓                      ↓                    ↓                ↓
[File Upload]    [Version Control]      [Validation]        [Connections]    [Collaborators]
```

---

## 📊 Implementation Priority

### **Phase 1: Core Data System**
- [ ] Card Data Schema
- [ ] Input/Output Managers  
- [ ] Basic Storage System
- [ ] Data Transformation Pipeline

### **Phase 2: Advanced Features**
- [ ] Mixed Cards Data Processing
- [ ] Node Communication System
- [ ] Real-time Data Streams
- [ ] Export/Import Functions

### **Phase 3: Collaboration & Sharing**
- [ ] Share Link System
- [ ] Collaboration Tools
- [ ] API Endpoints
- [ ] Version Control

### **Phase 4: Performance & Scale**
- [ ] Data Compression
- [ ] Caching Systems
- [ ] Background Processing
- [ ] Performance Monitoring
