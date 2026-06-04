
# ☀️ Smart Solar Energy Harvesting System with Automated Solar Tracking

A complete real-time monitoring dashboard for solar energy harvesting systems with automated solar tracking and comprehensive battery management.

## 📊 Features

### Solar Panel Monitoring
- ✅ **Real-time Voltage Monitoring** (0-50V range)
- ✅ **Current Measurement** (0-20A range)
- ✅ **Power Calculation** (P = V × I)
- ✅ **Panel Angle Tracking** (0-180° positioning)
- ✅ **Visual Angle Indicator** (Live rotation display)

### Battery Status & Management
- ✅ **Battery Voltage Monitoring**
- ✅ **Charge/Discharge Current Tracking**
- ✅ **State of Charge (SOC) Display** (%)
- ✅ **Temperature Monitoring** (°C)
- ✅ **Charging Status Detection** (Charging/Discharging/Idle)
- ✅ **Battery Health Indicator**
- ✅ **Cycle Count Tracking**
- ✅ **Estimated Remaining Life**

### Power Flow Analysis
- ✅ Real-time power input from solar panel
- ✅ Battery charging rate calculation
- ✅ Load power consumption tracking
- ✅ Overall system efficiency percentage
- ✅ Daily energy generated (kWh)
- ✅ Daily energy consumed (kWh)

### Smart Alerts & Notifications
- ✅ Low solar voltage alerts
- ✅ High temperature warnings
- ✅ Low battery level alerts
- ✅ System status updates
- ✅ Configurable alert thresholds

### Data Visualization
- ✅ Real-time multi-axis chart (Chart.js)
- ✅ Solar power trend analysis
- ✅ Battery SOC history
- ✅ Temperature trends
- ✅ 24-hour data retention

### Control Panel
- ✅ Max panel angle adjustment
- ✅ Min solar voltage threshold setting
- ✅ Max temperature threshold setting
- ✅ Min battery alert level setting
- ✅ Auto-track toggle
- ✅ Data reset function
- ✅ CSV export functionality

## 🖥️ Dashboard Interface

### Main Sections

1. **Header & Status Bar**
   - System status indicator
   - Last update timestamp

2. **Solar Panel Output Section**
   - Voltage, Current, Power cards
   - Panel angle with visual indicator
   - Real-time progress bars

3. **Battery Status Section**
   - Battery voltage and current
   - State of Charge (SOC) percentage
   - Temperature monitoring
   - Battery health metrics

4. **Power Flow Section**
   - Solar input vs. battery charging
   - Load power consumption
   - System efficiency
   - Daily energy statistics

5. **Alerts & Notifications**
   - Color-coded alert system
   - Real-time status updates
   - Time-stamped notifications

6. **Real-Time Chart**
   - Multi-axis monitoring chart
   - Solar power trends
   - Battery SOC history
   - Temperature trends

7. **Control Panel**
   - Slider controls for thresholds
   - Action buttons
   - Auto-track toggle

## 🚀 Quick Start

### 1. Installation
Clone the repository:
```bash
git clone https://github.com/iqmalhkm02/IQMAL.git
cd IQMAL
```

### 2. Open Dashboard
Simply open `index.html` in your web browser:
```bash
# Using Python 3
python -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Or just open directly in browser
open index.html
```

### 3. Access Dashboard
Navigate to: `http://localhost:8000`

## 📁 File Structure

```
IQMAL/
├── index.html          # Main dashboard HTML
├── styles.css          # Responsive styling
├── script.js           # Real-time data management
├── README.md           # This file
└── hardware/           # Hardware implementation files
    ├── arduino_code/
    ├── esp32_code/
    └── sensor_configs/
```

## ⚙️ Hardware Integration

### Recommended Sensors

**Solar Panel Monitoring:**
- INA226 Bi-directional Current Monitor
- Voltage divider circuit for panel voltage
- Rotary encoder for angle tracking

**Battery Management:**
- INA226 (dual-channel for voltage and current)
- NTC Thermistor for temperature
- BMS (Battery Management System) for SOC

### Microcontroller Options

- **Arduino Mega 2560** - Full-featured
- **ESP32** - WiFi connectivity, recommended
- **Arduino Uno** - Minimal setup

## 📡 Data Communication (Future Versions)

### WiFi Integration (ESP32)
- Real-time data streaming
- Cloud data logging
- Remote monitoring
- Mobile app compatibility

### MQTT Support
- IoT platform integration
- Edge device communication
- Scalable architecture

### API Endpoints
- REST API for data retrieval
- WebSocket for real-time updates
- SD card backup logging

## 🎛️ Configuration Guide

### Threshold Settings

1. **Max Panel Angle:** 0-90° (typical: 60°)
2. **Min Solar Voltage:** 0-50V (typical: 18V)
3. **Max Temperature:** 20-60°C (typical: 45°C)
4. **Min Battery Alert:** 5-50% (typical: 20%)

### Auto-Track Feature
- Enable/disable automatic solar position adjustment
- Follows optimal sun angle throughout day
- Manual angle override available

## 📊 Monitoring Metrics

| Parameter | Range | Unit | Update Rate |
|-----------|-------|------|------------|
| Solar Voltage | 0-50 | V | 2 sec |
| Solar Current | 0-20 | A | 2 sec |
| Solar Power | 0-400 | W | 2 sec |
| Panel Angle | 0-180 | ° | 2 sec |
| Battery Voltage | 0-60 | V | 2 sec |
| Battery Current | 0-20 | A | 2 sec |
| Battery SOC | 0-100 | % | 2 sec |
| Temperature | 0-60 | °C | 2 sec |

## 🎨 Customization

### Color Scheme
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #FFC107;
    --secondary-color: #4CAF50;
    --danger-color: #FF6B6B;
    /* ... more colors ... */
}
```

### Update Frequency
Modify in `script.js`:
```javascript
setInterval(() => {
    this.generateSimulatedData();
    this.updateAllMetrics();
}, 2000); // Change 2000 to desired milliseconds
```

## 📈 Data Export

### CSV Export
- Click "Export Data" button
- Downloads timestamped CSV file
- Compatible with Excel/Google Sheets
- Includes all monitoring parameters

### Historical Analysis
- 24-hour rolling window
- Timestamp-based records
- Multi-parameter tracking

## 🔒 Security Features

- Client-side data processing (no server required initially)
- Local storage support for offline operation
- CORS-safe external data integration
- Secure HTTPS recommended for production

## 🐛 Troubleshooting

### Chart Not Displaying
- Ensure Chart.js CDN is accessible
- Check browser console for errors
- Verify canvas element in HTML

### Data Not Updating
- Check JavaScript console for errors
- Verify update interval is set
- Ensure browser JavaScript is enabled

### Styling Issues
- Clear browser cache (Ctrl+Shift+Delete)
- Check CSS file is loading
- Verify viewport meta tag in HTML

## 🔧 Development

### Adding New Metrics
1. Add HTML element with unique ID
2. Create update function in JavaScript
3. Style with appropriate CSS classes
4. Add to data update interval

### Extending Features
- Add data logging to IndexedDB
- Implement WebSocket real-time sync
- Create mobile responsive views
- Add predictive analytics

## 📚 API Documentation

### Data Structure
```javascript
{
    solarData: {
        voltage: 24.8,      // Volts
        current: 8.5,       // Amperes
        power: 210.8,       // Watts
        angle: 35           // Degrees
    },
    batteryData: {
        voltage: 48.2,      // Volts
        current: 5.2,       // Amperes
        soc: 82,            // Percentage
        temperature: 28,    // Celsius
        status: 'charging'  // Status
    },
    historicalData: {
        timestamps: [],     // Time strings
        solarPower: [],     // Power values
        batterySOC: [],     // SOC values
        temperature: []     // Temp values
    }
}
```

## 📝 License

MIT License - Feel free to use and modify for personal/commercial projects

## 🤝 Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Submit a pull request

## 📧 Support

For issues, questions, or suggestions:
- Open an issue on GitHub
- Check existing documentation
- Review hardware connection guide

## 🎯 Roadmap

- [ ] Mobile app (React Native)
- [ ] Cloud integration
- [ ] Predictive analytics
- [ ] Multi-system dashboard
- [ ] Advanced energy reports
- [ ] IoT platform support
- [ ] Machine learning optimization
- [ ] 3D visualization

## 🌟 Features Coming Soon

- Real hardware integration examples
- LoRaWAN support
- Bluetooth connectivity
- Voice control interface
- Progressive Web App (PWA)
- Dark mode toggle
- Multi-language support

---

**Created by:** IQMAL Energy Systems  
**Version:** 1.0  
**Last Updated:** 2026-06-04

⭐ If you find this useful, please star the repository!
