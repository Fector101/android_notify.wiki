# Android-Notify Wiki

Welcome to the **Android-Notify** Wiki! This documentation serves as a comprehensive guide to help you understand, configure, and utilize the library effectively.

## 📚 Table of Contents

1. <a href="#-introduction">Introduction</a>
2. <a href="#-getting-started">Getting Started</a>
3. <a href="#-notification-styles">Notification Styles</a>
4. <a href="#-advanced-features">Advanced Features</a>
5. <a href="#-permission-management">Permission Management</a>
6. <a href="#-error-handling">Error Handling</a>
7. <a href="#-best-practices">Best Practices</a>
8. <a href="#-contribution-guide">Contribution Guide</a>
9. <a href="#-faqs">FAQs</a>
10. <a href="#-troubleshooting">Troubleshooting</a>



---

## 📖 Introduction

**Android-Notify** is a Python library tailored for creating and managing Android notifications in Kivy Android applications. It simplifies the process of sending customized notifications with various styles while handling Android-specific nuances.

Key Features:
- Easy to integrate and configure.
- Multiple notification styles.
- Handles notification permissions automatically.
- Suitable for both small and large-scale apps.

---

## 🚀 Getting Started

### Installation
Ensure you have the following in your `buildozer.spec` file:
```ini
requirements = python3, kivy, pyjnius, android-notify
android.permissions = POST_NOTIFICATIONS
android.gradle_dependencies = androidx.core:core:1.6.0, androidx.core:core-ktx:1.15.0
android.enable_androidx = True
```

Install via pip:
```bash
pip install android-notify
```

### Basic Usage
```python
from android_notify import Notification

notification = Notification(
    title='Hello',
    message='This is a basic notification.'
)
notification.send()
```

---

## 🎨 Notification Styles

### Supported Styles:
1. **Simple**: Basic notification with title and message.
2. **Progress**: Display progress updates.
3. **Big Text**: Expandable notification for long text.
4. **Inbox**: Multiple-line notifications.
5. **Big Picture**: Notifications with images.
6. **Large Icon**: Custom icons in notifications.

#### Example: Progress Notification
```python
notification = Notification(
    title='Downloading...',
    message='0% complete',
    style='progress',
    progress_max_value=100,
    progress_current_value=0
)
notification.send()
```

---

## ⚙️ Advanced Features

- **Update Notifications:** Dynamically change the title or message.
- **Silent Notifications:** Notifications without sound or alerts.
- **Channel Management:** Organize notifications into channels.

#### Example: Silent Notification
```python
notification = Notification(
    title='Background Update',
    silent=True
)
notification.send()
```

---

## 🔑 Permission Management
- Ensure `POST_NOTIFICATIONS` permission is declared.
- Verify notification settings in the Android system UI.

---

## 🛠️ Error Handling
- Invalid style names suggest alternatives.
- Missing image files raise detailed `FileNotFoundError`.
- Invalid arguments display valid options.

---

## 🌟 Best Practices
- Use meaningful channel names.
- Test across multiple Android versions.
- Avoid frequent updates for progress notifications.

---

## 🤝 Contribution Guide
We welcome contributions! Follow these steps:
1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Submit a pull request.

---

## ❓ FAQs
- **Q:** Does it work on non-Android devices?
  - **A:** No, it’s designed specifically for Android.
- **Q:** How do I debug notifications?
  - **A:** Enable logs with `Notification.logs = True`.

---

## 🐞 Troubleshooting
- Enable logs for debugging.
- Verify paths to image files.
- Check Android notification settings.

---

## 📬 Support
For further assistance, feel free to open an issue on our [[GitHub Issues](https://github.com/Fector101/android_notify/issues)](https://github.com/Fector101/android_notify/issues) page.

Happy coding! 🚀