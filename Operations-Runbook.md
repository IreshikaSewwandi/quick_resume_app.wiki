# 🛠️ Quick Resume App – Operations Runbook

## 📌 Overview

This runbook provides step-by-step instructions for setting up, maintaining, debugging, and recovering the Quick Resume App Flutter application deployed via GitHub Pages and distributed as a mobile application.

* Project Type: Flutter-based Cross-platform App
* Tech Stack: Flutter, Dart
* Storage: Cloud Storage & Local Cache
* Deployment: GitHub Pages (Web) & App Stores (Mobile)
* CI/CD: GitHub Actions
* Repository: https://github.com/IreshikaSewwandi/quick_resume_app.git

## ⚙️ 1. Development Environment Setup

<html>
<body>

  <table>
    <thead>
      <tr>
        <th>Step</th>
        <th>Task</th>
        <th>Command / Action</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>1</td>
        <td>Install Flutter SDK</td>
        <td>Follow <a href="https://docs.flutter.dev/get-started/install" target="_blank">Flutter installation guide</a></td>
      </tr>
      <tr>
        <td>2</td>
        <td>Clone the repository</td>
        <td><code>git clone https://github.com/IreshikaSewwandi/quick_resume_app.git</code></td>
      </tr>
      <tr>
        <td>3</td>
        <td>Navigate to project directory</td>
        <td><code>cd quick_resume_app</code></td>
      </tr>
      <tr>
        <td>4</td>
        <td>Get dependencies</td>
        <td><code>flutter pub get</code></td>
      </tr>
      <tr>
        <td>5</td>
        <td>Run development version</td>
        <td><code>flutter run</code></td>
      </tr>
      <tr>
        <td>6</td>
        <td>Make changes and commit</td>
        <td><code>git add . && git commit -m "your message"</code></td>
      </tr>
      <tr>
        <td>7</td>
        <td>Push to appropriate branch</td>
        <td><code>git push origin &lt;branch-name&gt;</code></td>
      </tr>
    </tbody>
  </table>

</body>
</html>

## 🚀 2. Deployment Instructions

### Web Deployment (GitHub Pages)
Deployment is automatically handled via **GitHub Actions**.

### 🔄 CI/CD Flow:

* Pull requests to main trigger the development deployment workflow
* Merges to main trigger the production deployment workflow using blue-green strategy
* The workflow builds Flutter web and publishes to GitHub Pages

### ✅ No manual deployment required for web version.
To check:

* Go to Actions tab → verify green check ✅
* Visit deployed site: https://ireshikasewwandi.github.io/quick_resume_app/

## 🧪3. Manual Testing Checklist

* Create new resume with each template
* Edit and save resume data
* Export as PDF and DOCX
* Test responsive layout on various screen sizes
* Verify offline functionality

## 🧯 4. Debugging Steps

<html>
<body>

  <table>
    <thead>
      <tr>
        <th>Issue</th>
        <th>Solution</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>App crashing at startup</td>
        <td>Check Flutter version compatibility with <code>flutter doctor</code>
</td>
      </tr>
      <tr>
        <td>Cloud sync not working</td>
        <td>Verify network connectivity and authentication status</td>
      </tr>
      <tr>
        <td>PDF export failing</td>
        <td>Check console logs; ensure PDF plugin is properly initialized</td>
      </tr>
      <tr>
        <td>GitHub Actions failed</td>
        <td>Go to Actions tab → Click the failed job → Review logs</td>
      </tr>
      <tr>
        <td>Templates not loading</td>
        <td>Verify asset paths in <code>pubspec.yaml</code> and template service</td>
      </tr>
      <tr>
        <td>Blue-green deployment stuck</td>
        <td>Check deployment logs; manually switch traffic if necessary</td>
      </tr>
    </tbody>
  </table>

</body>
</html>

## 🔄 5. Backup & Recovery

### Local Recovery (Development)

**1. Source Code:**
* All code is versioned in GitHub
* Use <code>git checkout [commit-hash]</code> to restore specific version

**2. Environment Configuration:**
* Environment variables are stored in secure GitHub Secrets
* CI/CD configuration in <code>.github/workflows/</code>

## 📦 6. Project Structure

![image](https://github.com/user-attachments/assets/a9041aa9-0ff7-41a6-b79a-1c80dfb789d6)

## 👨‍🔧 7. Maintenance Tasks

* Use only the main branch to commit production-ready code
* Monitor storage usage and API call quotas
* Review GitHub Actions logs after each push