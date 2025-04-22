# ⚙️ Technical Design Document (TDD)

## 📌 Overview

This document outlines the technical architecture, design choices, and development workflow for the Quick Resume App project. It is a cross-platform mobile application built using Flutter/Dart with cloud storage integration. The application is deployed to both mobile platforms and the web via GitHub Pages using a CI/CD pipeline.

## 🏗️ Architecture Overview

![image](https://github.com/user-attachments/assets/7bb111f9-e0d1-4ca8-ae21-895e9c588e3c)

## 📁 Folder Structure

![image](https://github.com/user-attachments/assets/96e80c0b-96b0-4725-9ec8-68ab3894d764)

## 🔧 Technology Stack

<table>
    <thead>
      <tr>
        <th>Layer</th>
        <th>Technology</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Frontend </td>
        <td>Flutter</td>
      </tr>
      <tr>
        <td>State Management</td>
        <td>local Storage</td>
      </tr>
      <tr>
        <td>PDF Generation</td>
        <td>pdf package</td>
      </tr>
      <tr>
        <td>DOCX Generation</td>
        <td>docx package</td>
      </tr>
      <tr>
        <td>Deployment</td>
        <td>GitHub Pages</td>
      </tr>
      <tr>
        <td>CI/CD</td>
        <td>GitHub Actions</td>
      </tr>
    </tbody>
  </table>

## 🔄 Data Flow

### User Authentication Flow

* User login/signup via email or social providers

### Resume Creation Flow

* Template selection
* Data input through form interfaces
* Real-time preview generation
* Auto-save functionality to prevent data loss

### Export Flow

* Format selection (PDF/DOCX)
* Document generation and preview
* download DOCX or PDF

## 🛠️ Development Workflow

* * Feature planning in GitHub Projects
* * Branch creation for feature development
* * Pull Request with code review requirements
* * Automated testing in CI pipeline
* * Deployment to development environment