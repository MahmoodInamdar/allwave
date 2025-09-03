# AV BOQ Generator & Support Chatbot

AI-powered application for generating Bills of Quantities (BOQs) for Audio-Visual systems and providing technical support assistance.

## 🎯 Features

### 📊 BOQ Generator
- **Intelligent Questionnaire**: Smart questions based on room type and requirements
- **Historical Data Integration**: Uses 22+ historical BOQ files with 38 reference images
- **AVIXA Compliance**: Automated compliance checking against industry standards
- **OEM Validation**: Only recommends products from approved vendor list (170+ brands)
- **Excel Export**: Professional BOQ export in industry-standard format

### 💬 Support Chatbot
- **Technical FAQ**: AI-powered responses to AV equipment questions
- **Web Integration**: Real-time information from manufacturer websites
- **Anti-Hallucination**: Fact-checked responses with source verification
- **Manufacturer Support**: Direct integration with support resources

### 🔧 Data Management
- **Automated Extraction**: Processes Excel files and reference images
- **Vector Database**: ChromaDB for semantic search of historical data
- **Metadata Storage**: OpenAI Vision API for layout understanding

## 🚀 Quick Start

### 1. Environment Setup
```bash
# Copy environment template
cp .env.template .env

# Add your OpenAI API key to .env
OPENAI_API_KEY=your_api_key_here
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Process Raw Data
```bash
python src/data_extractor.py
```

### 4. Run Application
```bash
streamlit run app.py
```

## 📁 Project Structure

```
allwavedemo1/
├── app.py                          # Main Streamlit application
├── requirements.txt                # Python dependencies
├── .env.template                   # Environment configuration template
├── av_oem_list_2025.csv           # Approved vendor list
├── src/
│   ├── data_extractor.py          # Data processing orchestrator
│   ├── boq_generator.py           # BOQ generation engine
│   └── chatbot.py                 # Support chatbot implementation
├── utils/
│   ├── excel_processor.py         # Excel data extraction
│   ├── image_processor.py         # Image analysis with OpenAI Vision
│   ├── vector_store.py            # ChromaDB vector database
│   ├── oem_manager.py             # OEM list management
│   └── excel_exporter.py          # Excel export functionality
├── rawdata/
│   ├── excel/                     # 22 historical BOQ Excel files
│   └── photo/                     # 38 reference Excel screenshots
├── data/                          # Processed data storage
├── exports/                       # Generated BOQ exports
└── tests/                         # Test files
```

## 💡 Usage Guide

### BOQ Generation Workflow

1. **Select Room Type**: Choose from Meeting Room, Board Room, Training Room, etc.
2. **Specify Requirements**: Answer intelligent questionnaire about capacity, platform, dimensions
3. **AI Processing**: System searches historical data and generates customized BOQ
4. **Review & Export**: Review generated BOQ, check compliance, export to Excel

### Chatbot Usage

1. **Ask Questions**: Type AV-related questions about equipment, setup, or troubleshooting
2. **Get Responses**: Receive AI-powered answers with manufacturer information
3. **Follow Suggestions**: Use provided troubleshooting steps and recommendations

### Supported Room Types
- **Meeting Rooms**: 4-12 person collaboration spaces
- **Board Rooms**: Executive presentation environments  
- **Training Rooms**: Educational spaces with interactive displays
- **Collaboration Spaces**: Open area UC setups
- **Reception Areas**: Digital signage and basic AV
- **Cafeteria**: Background audio and digital menu displays

### Supported UC Platforms
- Microsoft Teams (Teams Rooms/Surface Hub)
- Zoom (Zoom Rooms/Hardware partners)
- Google Meet (Meet hardware/Chromebook integration)
- Cisco Webex (Room/Desk/Board series)
- Multi-platform compatibility

## 🔧 Configuration

### Environment Variables
```bash
# OpenAI Configuration
OPENAI_API_KEY=your_openai_api_key_here
OPENAI_MODEL=gpt-3.5-turbo                    # Cost-efficient model
OPENAI_VISION_MODEL=gpt-4-vision-preview      # For image analysis

# Application Settings  
DEBUG=True
MAX_TOKENS=2000
TEMPERATURE=0.1

# Data Paths
RAW_DATA_PATH=./rawdata
PROCESSED_DATA_PATH=./data
OEM_LIST_PATH=./av_oem_list_2025.csv
```

## 🏗️ Technical Architecture

### Data Processing Pipeline
1. **Excel Extraction**: Multi-sheet BOQ data extraction using pandas/openpyxl
2. **Image Analysis**: OpenAI Vision API for Excel layout understanding
3. **Vector Storage**: ChromaDB for semantic search of historical data
4. **OEM Integration**: Approved vendor validation and recommendations

### AI Components
- **BOQ Generation**: GPT-3.5-turbo for cost-efficient BOQ creation
- **Image Understanding**: GPT-4-Vision for Excel screenshot analysis
- **Chatbot Responses**: GPT-3.5-turbo with web-scraped context
- **Semantic Search**: Sentence transformers for historical data retrieval

## 🔮 Future Enhancements

### Phase 2 - Advanced Features
- [ ] **Real-time Pricing**: Integration with distributor price feeds
- [ ] **CAD Integration**: AutoCAD/Revit plugin for room layout import
- [ ] **3D Visualization**: Room design preview with equipment placement
- [ ] **Advanced Analytics**: Cost optimization and trend analysis

### Phase 3 - Enterprise Features  
- [ ] **Multi-client Management**: Project tracking across organizations
- [ ] **Approval Workflows**: Review and approval processes
- [ ] **Integration APIs**: ERP/CRM system connections
- [ ] **Advanced Reporting**: Executive dashboards and analytics

### Phase 4 - AI Enhancements
- [ ] **Auto-Layout Design**: AI-powered optimal equipment placement
- [ ] **Predictive Maintenance**: Equipment lifecycle management
- [ ] **Voice Interface**: Voice-controlled BOQ generation
- [ ] **Mobile App**: iOS/Android companion application

## 🛡️ AVIXA Compliance

The application automatically validates designs against AVIXA standards:

- **Display Viewing Distances**: 0.5-1.5x screen height for 4K, 1.0-2.0x for HD
- **Camera Placement**: Eye level when seated, maximum 15° downward angle
- **Audio Coverage**: 8-foot pickup radius for microphones, 45° speaker dispersion
- **Room Acoustics**: Maximum 0.6 seconds reverberation time, NC35 ambient noise

## 📝 Data Sources

### Historical BOQ Data
- **22 Excel files** with multi-sheet BOQ structures
- **38 reference images** showing Excel layouts and formatting
- **170+ approved vendors** across 15 product categories
- **Room types**: Meeting, Board, Training, Collaboration, Reception, Cafeteria

### Approved Product Categories
- Displays & Projectors
- UC & Collaboration Devices  
- PTZ & Pro Video Cameras
- Audio: Microphones & Conferencing
- Audio: DSP & Processing
- Audio: Loudspeakers & Amplifiers
- Control, Matrix & Extenders
- AV over IP & Streaming
- Digital Signage Players & CMS
- Wireless Presentation
- Mounts, Racks & Enclosures
- Cables, Connectors & Infrastructure
- Network Switches (AV-friendly)
- Power, UPS & PDU

## 🐛 Troubleshooting

### Common Issues

**API Key Issues**
```bash
# Verify API key in .env file
cat .env | grep OPENAI_API_KEY
```

**Dependencies Issues**
```bash
# Reinstall requirements
pip install -r requirements.txt --upgrade
```

**Data Processing Issues**
```bash
# Check raw data structure
ls -la rawdata/excel/
ls -la rawdata/photo/
```

## 📞 Support

For technical issues or feature requests, please refer to:
- Application logs in the Data Management section
- Historical BOQ reference data in `rawdata/` directory
- OEM approved vendor list in `av_oem_list_2025.csv`

## 📄 License

Internal use application for AV system design and support.