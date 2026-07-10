# 🏠 SafeNest - Community-Based Child Safety Platform

![SafeNest Logo](https://leaderivano-coder.github.io/safenest/)

A secure, community-based platform for reporting child abuse cases in Uganda with role-based dashboards, anonymous reporting, and integration with national stakeholders.

---

## 🎯 Mission

SafeNest empowers communities to protect children by providing a safe, accessible, and anonymous reporting system that connects concerned citizens with law enforcement, NGOs, and social services.

---

## 🔹 Problem Statement

Communities in Uganda face significant challenges in reporting child abuse cases:
- **Limited Access**: Difficult reporting mechanisms and lack of awareness
- **Weak Linkages**: Disconnect between community members and formal reporting structures
- **Lack of Anonymity**: Fear of retaliation prevents victims and witnesses from reporting
- **Poor Documentation**: Insufficient evidence collection and case tracking

---

## ✅ Solution: SafeNest

SafeNest provides a comprehensive, digital-first platform that bridges the gap between communities and law enforcement:

- **🔐 Secure & Anonymous Reporting**: Submit reports without fear of identification
- **📱 User-Friendly Interface**: Accessible to community members with varying tech literacy
- **👥 Role-Based Dashboards**: 
  - Community Members: Report abuse anonymously
  - Teachers & Parents: Monitor and report concerning behaviors
  - Law Enforcement: Receive and manage cases
  - NGOs & Administrators: Track statistics and coordinate responses
- **📸 Multimedia Evidence**: Submit photos, videos, and documents as evidence
- **🔗 Stakeholder Integration**: Direct linkage with police, NGOs, and social services
- **📊 Analytics & Reporting**: Real-time dashboards for monitoring and response

---

## 📋 Features

### For Community Members
- Anonymous abuse reporting
- Case status tracking
- Direct messaging with authorities
- Educational resources on child safety

### For Teachers & Parents
- Report suspected abuse
- Access educational materials
- Participate in community forums
- View safety tips and best practices

### For Law Enforcement
- Dashboard for incoming reports
- Evidence management system
- Case tracking and updates
- Community statistics

### For Administrators
- System overview and analytics
- User management
- Report generation
- Stakeholder coordination

---

## 🛠️ Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript
- **Backend**: PHP
- **Database**: MySQL
- **Server**: Apache (XAMPP/WAMP)
- **Hosting**: GitHub Pages, Netlify

---

## 🚀 Setup Instructions

### Prerequisites
- XAMPP or WAMP server installed
- MySQL database access
- PHP 7.4+ support

### Step-by-Step Installation

1. **Create Database**
   ```bash
   # Create a MySQL database named safenest_db
   CREATE DATABASE safenest_db;
   ```

2. **Clone or Download Project**
   ```bash
   git clone https://github.com/leaderivano-coder/safenest.git
   ```

3. **Setup Project Files**
   - Copy project files to your server root:
     - XAMPP: `C:\xampp\htdocs\safenest\`
     - WAMP: `C:\wamp64\www\safenest\`

4. **Import Database Schema**
   - Open phpMyAdmin
   - Import `safenest.sql` into the `safenest_db` database

5. **Configure Database Connection**
   - Edit `config.php` with your database credentials:
   ```php
   $host = "localhost";
   $user = "root";
   $password = ""; // Your password
   $database = "safenest_db";
   ```

6. **Start Server**
   - Start Apache and MySQL services
   - Open browser and navigate to `http://localhost/safenest`

---

## 📁 Project Structure

```
safenest/
├── index.html                 # Homepage
├── about\ us.html            # About page
├── educate.html              # Educational resources
├── contact\ us.html          # Contact information
├── Report.html               # Reporting form
├── config.php                # Database configuration
├── css/                      # Stylesheets
├── javascript/               # JavaScript files
├── logs\ and\ icons/         # Assets and logos
└── images/                   # Image resources
```

---

## 🌐 Live Links

- **GitHub Pages**: [SafeNest on GitHub](https://leaderivano-coder.github.io/safenest/)
- **Netlify**: [SafeNest on Netlify](https://safenestug.netlify.app/)

---

## 👥 User Roles & Access

| Role | Permissions |
|------|------------|
| **Community Member** | Submit anonymous reports, view resources |
| **Teacher** | Report concerns, access guidelines |
| **Parent** | Monitor child safety, access tips |
| **Police Officer** | View reports, manage cases |
| **NGO Staff** | Coordinate responses, track statistics |
| **Admin** | System management, user administration |

---

## 📊 Key Statistics

- **Reports Handled**: Secure case documentation
- **Response Time**: Real-time notifications
- **Stakeholders**: Police, NGOs, Social Services
- **Coverage**: Community-based throughout Uganda

---

## 🔒 Security Features

- ✅ End-to-end encryption for sensitive data
- ✅ Anonymous reporting system
- ✅ Secure user authentication
- ✅ Role-based access control
- ✅ Data privacy compliance
- ✅ Audit trails for all activities

---

## 📚 Educational Resources

SafeNest includes comprehensive educational materials:
- Child safety guidelines
- Recognizing signs of abuse
- How to report safely
- Support resources and hotlines
- Community awareness materials

---

## 🤝 Contributing

We welcome contributions to improve SafeNest:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/YourFeature`)
3. Commit changes (`git commit -m 'Add YourFeature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Open a Pull Request

---

## 📞 Support & Contact

For questions, issues, or feedback:
- **Email**: [Contact us through the website](https://leaderivano-coder.github.io/safenest/)
- **GitHub Issues**: [Report issues here](https://github.com/leaderivano-coder/safenest/issues)
- **Website**: [Visit our site](https://safenestug.netlify.app/)

---

## 📄 License

This project is a UICT diploma project. All rights reserved.

---

## 🙏 Acknowledgments

- **Uganda Police Force** - Law enforcement partnership
- **NGOs & Social Services** - Community partners
- **Community Members** - Active participation and feedback
- **UICT** - Educational institution support

---

## 🎓 Project Information

- **Type**: UICT Diploma Project
- **Status**: Active
- **Repository**: [leaderivano-coder/safenest](https://github.com/leaderivano-coder/safenest)
- **Last Updated**: July 2026

---

## 📈 Vision for Future

- Mobile app development (iOS & Android)
- Multi-language support (beyond English)
- Enhanced AI-powered analysis
- Integration with international child protection agencies
- Real-time mapping of safety concerns
- Expanded training programs for stakeholders

---

**Together, we can make communities safer for children. 🏠💙**

---

*SafeNest - Where Communities Protect Children*
