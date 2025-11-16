# Hearing Amplification App - Design Guidelines

## Architecture Decisions

### Authentication
**No Authentication Required**
- This is a single-user utility app with no backend sync or social features
- All data is stored locally
- **Include a Settings screen** with:
  - User-customizable name field (optional)
  - App preferences (audio quality, auto-start, theme)
  - Bluetooth device management
  - Calibration settings

### Navigation Structure
**Stack-Only Navigation**
- Root screen: Main amplification control screen
- Modal screens accessible via header buttons:
  - Settings (gear icon in top-right)
  - Help/Tutorial (info icon in top-right)
- Simple, focused navigation for quick access to core functionality

### Information Architecture
1. **Main Amplification Screen** (root)
2. **Settings Screen** (modal)
3. **Help/Tutorial Screen** (modal)
4. **Bluetooth Device Selection** (nested under Settings)

## Screen Specifications

### 1. Main Amplification Screen
**Purpose**: Control real-time audio amplification

**Layout**:
- **Header**: 
  - Transparent background
  - Left: No button (root screen)
  - Right: Settings icon, Help/info icon
  - Title: "Hearing Aid" or app name
- **Main Content**:
  - Non-scrollable, centered vertical layout
  - Safe area insets: top = insets.top + Spacing.xl, bottom = insets.bottom + Spacing.xl
- **Floating Elements**: None

**Components** (vertical stack, centered):
1. **Connection Status Banner** (top)
   - Shows Bluetooth headphone connection status
   - Green when connected, amber when disconnected
   - Displays device name when connected
   
2. **Volume Slider** (primary control)
   - Large, accessible slider (min height: 60px touch target)
   - Range: 0-200% amplification
   - Current volume percentage displayed prominently above slider
   - Haptic feedback on value change
   
3. **Power Toggle** (center, prominent)
   - Large circular toggle button (100px diameter minimum)
   - Green background when ON, gray when OFF
   - Icon: microphone with sound waves
   - Label below: "TAP TO START" / "TAP TO STOP"
   - Drop shadow when active (shadowOffset: {width: 0, height: 2}, shadowOpacity: 0.10, shadowRadius: 2)
   
4. **Visual Audio Level Meter** (below toggle)
   - Real-time bar graph showing input audio levels
   - Color-coded: green (safe), yellow (loud), red (very loud)
   - Helps user see that microphone is working
   
5. **Quick Controls** (bottom)
   - Two preset buttons: "Quiet" (100%), "Loud" (150%)
   - Horizontal layout, equal width

**Visual Feedback**:
- Pulsing animation on power toggle when active
- Live audio meter updates at 30fps minimum
- Subtle vibration on state changes

### 2. Settings Screen
**Purpose**: Configure app preferences and audio settings

**Layout**:
- **Header**: 
  - Default opaque background
  - Left: Back/Close button
  - Right: None
  - Title: "Settings"
- **Main Content**:
  - Scrollable form layout
  - Safe area insets: top = Spacing.xl, bottom = insets.bottom + Spacing.xl
  - Form sections with clear dividers

**Components**:
- **Audio Settings Section**:
  - Audio Quality toggle (Standard/High)
  - Auto-start on connection toggle
  - Microphone gain adjustment slider
  
- **Bluetooth Section**:
  - Currently connected device display
  - "Select Device" button → navigates to device selection screen
  
- **Appearance Section**:
  - Theme selector (Light/Dark/Auto)
  
- **About Section**:
  - App version
  - Privacy notice
  - Open source licenses

### 3. Bluetooth Device Selection Screen
**Purpose**: Select which Bluetooth device to use for output

**Layout**:
- **Header**:
  - Default opaque background
  - Left: Back button
  - Right: Refresh button
  - Title: "Select Audio Device"
- **Main Content**:
  - List view of available Bluetooth devices
  - Pull-to-refresh enabled
  - Safe area insets: top = Spacing.xl, bottom = insets.bottom + Spacing.xl

**Components**:
- List items showing:
  - Device name
  - Device type icon
  - Connection status indicator
  - Checkmark for currently selected device

### 4. Help/Tutorial Screen
**Purpose**: First-time user guidance and troubleshooting

**Layout**:
- **Header**:
  - Default opaque background
  - Left: Close button
  - Title: "How to Use"
- **Main Content**:
  - Scrollable vertical layout with illustrated steps
  - Safe area insets: top = Spacing.xl, bottom = insets.bottom + Spacing.xl

**Components**:
- Step-by-step cards with icons
- Troubleshooting accordion section
- Safety warning about volume levels

## Design System

### Color Palette
**Primary Colors**:
- Primary Blue: #007AFF (iOS standard, for active states)
- Success Green: #34C759 (for connected/active states)
- Warning Amber: #FF9500 (for disconnected/caution states)
- Error Red: #FF3B30 (for high volume warnings)

**Neutrals**:
- Background (Light): #F2F2F7
- Background (Dark): #000000
- Card Background (Light): #FFFFFF
- Card Background (Dark): #1C1C1E
- Text Primary (Light): #000000
- Text Primary (Dark): #FFFFFF
- Text Secondary (Light): #8E8E93
- Text Secondary (Dark): #8E8E93

### Typography
- **Large Title**: SF Pro Display, 34pt, Bold (power toggle label)
- **Title 1**: SF Pro Display, 28pt, Bold (volume percentage)
- **Headline**: SF Pro Text, 17pt, Semibold (section headers)
- **Body**: SF Pro Text, 17pt, Regular (general text)
- **Caption**: SF Pro Text, 12pt, Regular (status text)

### Visual Design Principles
- **Minimalism**: Remove all non-essential UI elements for accessibility
- **High Contrast**: Ensure WCAG AAA compliance for text and controls
- **Large Touch Targets**: Minimum 44pt for all interactive elements
- **No Emojis**: Use Feather icons from @expo/vector-icons
- **Icons**: 
  - Microphone icon: "mic" from Feather
  - Settings: "settings" from Feather
  - Bluetooth: "bluetooth" from Feather
  - Help: "help-circle" from Feather
  - Volume: "volume-2" from Feather

### Interaction Design
- **All touchable elements**: Scale animation (0.95) on press + opacity (0.7)
- **Sliders**: Haptic feedback on value change (every 5% increment)
- **Toggle button**: Haptic feedback + 200ms scale animation
- **State changes**: Use spring animations (tension: 40, friction: 7)

### Accessibility Requirements
- **VoiceOver/TalkBack**: All controls must have descriptive labels
- **Dynamic Type**: Support text scaling up to 200%
- **Reduce Motion**: Disable animations when user preference is enabled
- **Volume Warnings**: Alert dialog when volume exceeds 150%
- **Color Blind Safe**: Don't rely solely on color for status (use icons + text)
- **Sound Indicators**: Visual indicators must accompany all audio feedback

### Required Assets
**None** - Use system icons exclusively for this utility app. The clean, minimal interface relies on standard Feather icons and native UI elements.