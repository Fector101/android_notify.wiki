# Android-Notify Wiki

Welcome to the **Android-Notify** Wiki! This documentation serves as a comprehensive guide to help you understand, configure, and utilize the library effectively.

## 📚 Table of Contents

1. [[Introduction](https://github.com/Fector101/android_notify/wiki/_new#introduction)](#introduction)
2. [[Getting Started](https://github.com/Fector101/android_notify/wiki/_new#getting-started)](#getting-started)
3. [[Notification Styles](https://github.com/Fector101/android_notify/wiki/_new#notification-styles)](#notification-styles)
4. [[Advanced Features](https://github.com/Fector101/android_notify/wiki/_new#advanced-features)](#advanced-features)
5. [[Permission Management](https://github.com/Fector101/android_notify/wiki/_new#permission-management)](#permission-management)
6. [[Error Handling](https://github.com/Fector101/android_notify/wiki/_new#error-handling)](#error-handling)
7. [[Best Practices](https://github.com/Fector101/android_notify/wiki/_new#best-practices)](#best-practices)
8. [[Contribution Guide](https://github.com/Fector101/android_notify/wiki/_new#contribution-guide)](#contribution-guide)
9. [[FAQs](https://github.com/Fector101/android_notify/wiki/_new#faqs)](#faqs)
10. [[Troubleshooting](https://github.com/Fector101/android_notify/wiki/_new#troubleshooting)](#troubleshooting)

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