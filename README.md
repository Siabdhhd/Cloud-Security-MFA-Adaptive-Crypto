# Cloud Security: Multi-Factor Authentication & Adaptive Cryptography with ML

A comprehensive cloud security system implementing multi-factor authentication (MFA) and adaptive cryptography using machine learning techniques for enhanced security.

## 📋 Project Overview

This project demonstrates an enterprise-grade cloud security solution that combines:
- **Multi-Factor Authentication (MFA)**: TOTP, SMS, Email, and Biometric authentication
- **Adaptive Cryptography**: ML-based dynamic encryption algorithm selection
- **Anomaly Detection**: Real-time threat detection using machine learning
- **Cloud Integration**: AWS/Azure/GCP compatible architecture

## 🏗️ Architecture

```
├── Authentication Service (MFA)
├── Cryptography Engine (Adaptive)
├── ML Pipeline (Anomaly Detection)
├── API Gateway
├── Database Layer
└── Cloud Integration
```

## 📦 Installation

### Prerequisites
- Python 3.8+
- pip/conda
- PostgreSQL/MongoDB
- Redis

### Setup

```bash
# Clone repository
git clone https://github.com/Siabdhhd/Cloud-Security-MFA-Adaptive-Crypto.git
cd Cloud-Security-MFA-Adaptive-Crypto

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Setup database
python setup_db.py

# Run application
python app.py
```

## 🔐 Features

### 1. Multi-Factor Authentication
- TOTP (Time-based One-Time Password)
- SMS OTP Verification
- Email OTP Verification
- Biometric Authentication (Fingerprint/Face)
- Backup Codes

### 2. Adaptive Cryptography
- ML-based encryption algorithm selection
- Dynamic key generation
- Real-time security assessment
- Automatic algorithm switching based on threat levels

### 3. Machine Learning Components
- Anomaly Detection Models
- Risk Scoring
- Pattern Recognition
- Behavior Analytics

### 4. Cloud Security
- AWS/Azure/GCP Integration
- Compliance Frameworks (GDPR, HIPAA, PCI-DSS)
- Audit Logging
- Zero-Trust Architecture

## 📚 API Documentation

### Authentication Endpoints
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login with risk assessment
- `POST /api/auth/refresh` - Refresh access token
- `POST /api/auth/logout` - Logout
- `POST /api/auth/change-password` - Change password

### MFA Endpoints
- `POST /api/mfa/setup/totp` - Setup TOTP
- `POST /api/mfa/verify/totp` - Verify TOTP token
- `POST /api/mfa/setup/sms` - Setup SMS OTP
- `POST /api/mfa/verify/sms` - Verify SMS OTP
- `GET /api/mfa/devices` - List MFA devices
- `DELETE /api/mfa/device/<id>` - Delete device

### Cryptography Endpoints
- `POST /api/crypto/keys/generate` - Generate encryption key
- `POST /api/crypto/encrypt` - Encrypt data
- `POST /api/crypto/decrypt` - Decrypt data
- `GET /api/crypto/keys` - List encryption keys
- `PUT /api/crypto/keys/<id>/rotate` - Rotate key
- `GET /api/crypto/adaptive/recommend` - Get algorithm recommendation

### Security Endpoints
- `GET /api/security/risk-score` - Get user risk score
- `GET /api/security/audit-logs` - Get audit logs
- `POST /api/security/anomaly/detect` - Detect anomalies
- `GET /api/security/threat-level` - Get threat level
- `GET /api/security/login-history` - Get login history
- `GET /api/security/mfa-status` - Get MFA status

## 🤝 Contributing

Contributions are welcome! Please read CONTRIBUTING.md first.

## 📄 License

MIT License - see LICENSE file for details

## 👨‍💻 Author

Siabdhhd - Final Year Project

## 📧 Contact

For questions, email: contact@example.com
