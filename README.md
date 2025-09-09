# Local Cookies Chrome Extension

A Chrome extension that allows you to copy selected cookies from the current website origin to localhost, making it easier to test and develop applications locally with the same authentication state.

## Installation

1. **Enable Developer Mode**
   - Open Chrome and navigate to `chrome://extensions/`
   - Toggle the "Developer mode" switch in the top right corner

2. **Load the Extension**
   - Click the "Load unpacked" button
   - Select the folder containing this extension
   - The extension will appear in your extensions list and be ready to use

3. **Usage**
   - Navigate to any website
   - Click the extension icon in your browser toolbar
   - Configure which cookies to copy in the extension options
   - The selected cookies will be copied to localhost for local development

## Features

- Copy cookies from any website to localhost
- Configurable cookie selection
- Works with authentication cookies for local development
- Simple one-click operation

## Permissions

This extension requires the following permissions:
- `cookies` - To read and write cookies
- `activeTab` - To access the current tab's origin
- `storage` - To save extension settings
- `notifications` - To show status updates
