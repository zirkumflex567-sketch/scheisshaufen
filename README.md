# Kartoffel Automation Framework

A cross-platform automation framework for game interactions, macro management, and real-time combat monitoring.

## Quick Start

### Prerequisites
- Python 3.8+
- Windows (for full features) or Linux (for development)

### Installation

```bash
# Clone repository (see GIT_CONFIG.md for SSH setup)
git clone <Official Repository URL from GIT_CONFIG.md>
cd kartoffel

# Install dependencies
pip install -r requirements.txt

# Run application
python main.py
```

**Git Setup:** For SSH key configuration and repository details, see [GIT_CONFIG.md](GIT_CONFIG.md).

## Core Features

### 1. Macro System
- Record and playback sequences of keyboard/mouse actions
- Support for complex timing and conditions
- Template-based action recognition
- Full macro library management

### 2. Combat Monitoring
- Real-time combat log file watching
- Spell/debuff detection with templates or OCR
- Interrupt and crowd control management
- Health and resource tracking
- 82-spell interrupt database with full configurability

### 3. Automation Engine
- Event-driven action system
- Multi-mode support: Macro, Template, Timer, Sequence
- Reactive triggers based on game state
- Status overlay with real-time display

### 4. Template System
- Image-based action recognition
- Region capture and matching
- Configurable match thresholds
- Template library management

### 5. Project Management
- Save and load automation projects
- Import/export configurations
- State persistence across sessions
- Multi-project support

## Project Structure

```
kartoffel/
├── src/                          # Source code
│   ├── core/                     # Core automation engine
│   │   ├── automation_engine.py  # Main execution loop
│   │   ├── macro_system.py       # Macro recording/playback
│   │   ├── combat_monitor.py     # Combat log monitoring
│   │   ├── template_manager.py   # Template matching
│   │   ├── combat_log_parser.py  # ACT log parsing
│   │   └── interrupt_database.py # Interrupt spell database
│   ├── ui/                       # User interface
│   │   ├── gui_control.py        # Main control window
│   │   ├── gui_combat.py         # Combat monitoring UI
│   │   ├── gui_template.py       # Template management UI
│   │   ├── status_overlay.py     # Real-time status display
│   │   └── settings_dialog.py    # Settings management
│   ├── config.py                 # Central configuration
│   ├── models.py                 # Data models
│   ├── logger.py                 # Logging utilities
│   └── project_manager.py        # Project file handling
├── config/                       # Configuration files (JSON)
├── data/                         # Application data
│   └── templates/                # Image templates
├── macros/                       # Macro definitions (.ffmacro)
├── scripts/                      # Utility scripts
├── tests/                        # Test suite
├── docs/                         # Documentation
├── main.py                       # Application entry point
└── requirements.txt              # Python dependencies
```

## Configuration

### Main Configuration
`config/ff_config.json` - Application settings

### UI State
`config/ui_state.json` - Window geometry, settings, overlay state

### Interrupt Database
`config/interrupt_database.csv` - 82 spells with interrupt properties

## Documentation

- **[ARCHITECTURE.md](docs/ARCHITECTURE.md)** - System design and data flow
- **[DEVELOPMENT.md](docs/DEVELOPMENT.md)** - Development guidelines and workflow
- **[API_REFERENCE.md](docs/API_REFERENCE.md)** - Core API documentation
- **[CHANGELOG.md](docs/CHANGELOG.md)** - Complete version history
- **[START_HERE.md](START_HERE.md)** - AI assistant onboarding

## Testing

Run the test suite:

```bash
# Quick test (core functionality)
python -m pytest tests/

# Specific test file
python -m pytest tests/test_interrupt_manager.py

# With verbose output
python -m pytest tests/ -v
```

## Key Components

### Automation Engine
- Event-driven action execution
- Multi-mode support (Template, Macro, Timer, Sequence)
- Combat log reactive triggers
- Real-time status overlay

### Combat Monitor
- ACT combat log parsing
- Real-time spell detection
- Interrupt/CC watcher system
- Health and resource tracking
- 82-spell database with filtering

### Template System
- Template capture from region
- Image matching with configurable threshold
- Multi-template support
- Template library organization

### Macro System
- Record keyboard/mouse sequences
- Playback with timing
- Action composition
- Macro library management

## Platform Support

### Windows (Full Support)
- All features functional
- Direct input support via pydirectinput
- Window management and transparency

### Linux (Development)
- All core logic functional
- GUI supported
- Limited input/screenshot (mockable)
- Suitable for development and testing

## Requirements

### Python Packages
- opencv-python - Image processing
- pyautogui - Screen capture
- pydirectinput - Direct input (Windows)
- keyboard - Global hotkey detection
- Pillow - Image manipulation
- tkinter - GUI framework

### System Dependencies
- Python 3.8+
- Tkinter (python3-tk on Linux)

## Configuration Workflow

1. **Initial Setup**
   - Launch `python main.py`
   - Configure combat log path in Settings tab
   - Select interrupt database file
   - Set up hotkeys

2. **Template Capture**
   - Go to Template tab
   - Click "Capture Region" to select area
   - Save as new template
   - Set match threshold

3. **Create Macros**
   - Go to Macro tab
   - Click "Record" to capture actions
   - Play back to verify
   - Add to project

4. **Combat Monitoring**
   - Select spell from interrupt database
   - Configure interrupt/CC keys
   - Choose detection mode (template or log)
   - Enable watcher

5. **Run Automation**
   - Load project
   - Enable status overlay
   - Press hotkeys to trigger actions
   - Monitor real-time activity

## Architecture Overview

### Data Flow
```
Combat Log → Parser → Monitor → Watchers → Actions
                ↓
          Template Matching → Status Overlay
                ↓
         Input System → Game Input
```

### State Management
- UI State: Saved to `config/ui_state.json`
- Project State: Saved to `.ffproj` files
- Configuration: Saved to `config/ff_config.json`
- Database: Saved to `config/interrupt_database.csv`

## Development Guidelines

### Code Organization
- Platform-specific code isolated in `src/core/platform/`
- UI components in `src/ui/` with clean separation
- Core logic in `src/core/` (platform-agnostic)
- Models in `src/models.py` (data structures)

### Adding Features
1. Define data models in `models.py`
2. Implement core logic in `src/core/`
3. Create UI components in `src/ui/`
4. Add tests in `tests/`
5. Update documentation

### Code Style
- Follow PEP 8
- Use type hints where practical
- Document complex logic
- Add tests for new features
- Keep functions focused and small

## Troubleshooting

### Common Issues

**App won't start**
- Check Python version (3.8+)
- Verify all dependencies installed
- Check `logs/` for error messages

**Templates not matching**
- Adjust threshold in settings
- Capture new template with better contrast
- Check region coordinates

**Hotkeys not responding**
- Verify game window is focused
- Check keyboard detection working in other apps
- Review hotkey configuration

**Combat log not detecting**
- Verify ACT combat log file path correct
- Check log file permissions
- Ensure game is running and combat active

## License and Attribution

This is an automation framework for game interactions.

## Support and Contributing

For issues, questions, or contributions:
1. Check existing documentation
2. Review test cases for usage examples
3. Check archived documentation in `docs/archive/`
4. Examine source code for implementation details
#   s c h e i s s h a u f e n  
 