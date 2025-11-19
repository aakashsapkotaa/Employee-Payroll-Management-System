# 💼 Employee Payroll Management System

A comprehensive Java Swing application for managing employee payroll with support for different employee types, automatic tax calculations, and detailed pay slip generation.

## ✨ Features

### Employee Management
- **Multiple Employee Types**: 
  - Salaried Employees (Full-time/Part-time)
  - Hourly Employees
- **Employee Database**: Add, edit, delete employee records
- **Employee Search**: Quick search by ID or name

### Payroll Calculation
- **Automatic Calculations**:
  - Gross Pay computation
  - Tax deductions (Social Security: 5%, Health Tax: 10%)
  - HRA (House Rent Allowance): 15% for salaried employees
  - Hourly bonus: Flat $50 for hourly employees
- **Manual Adjustments**:
  - Custom allowances
  - Additional deductions
  - Insurance premiums

### Advanced Features
- **Pay Slip Generation**: Detailed pay slips with all components
- **Secure Authentication**: Password-protected admin access
- **Data Persistence**: Save/load employee and payroll data
- **Batch Processing**: Process multiple payrolls simultaneously
- **Report Generation**: Monthly/yearly payroll reports

### Security
- **Password Hashing**: Secure password storage using PBKDF2
- **Role-based Access**: Admin and viewer roles
- **Audit Trail**: Track all payroll modifications

## 🛠️ Technologies Used

- **Java 11+**
- **Swing GUI Framework**
- **Java Security (SecureRandom, PBKDF2)**
- **Java NIO for file operations**
- **Java Time API**
- **Abstract Classes and Inheritance**

## 📋 Prerequisites

- Java Development Kit (JDK) 11 or higher
- Any Java IDE or command line

## 🚀 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/Payroll-System.git
   cd "Payroll System"
   ```

2. **Compile the application**
   ```bash
   javac EmployeePayrollSystem_Complete.java
   ```

3. **Run the application**
   ```bash
   java EmployeePayrollSystem_Complete
   ```

## 📖 Usage

### Adding Employees

#### Salaried Employee
1. Click "Add Employee" → Select "Salaried"
2. Enter:
   - Employee ID
   - Name
   - Basic Salary
   - Full-time/Part-time status
3. Click "Save"

#### Hourly Employee
1. Click "Add Employee" → Select "Hourly"
2. Enter:
   - Employee ID
   - Name
   - Hourly Rate
   - Hours Worked
3. Click "Save"

### Processing Payroll
1. Select employee(s) from the list
2. Enter additional allowances/deductions if needed
3. Enter insurance amount
4. Click "Calculate Payroll"
5. Review calculations
6. Click "Process" to finalize

### Generating Reports
1. Go to "Reports" tab
2. Select report type:
   - Individual Pay Slip
   - Department Summary
   - Monthly Payroll Report
   - Annual Summary
3. Choose export format (PDF/CSV)

## 🎯 Project Structure

```
Payroll System/
├── EmployeePayrollSystem_Complete.java  # Main application
├── Employee.java                        # Abstract employee class
├── SalariedEmployee.java               # Salaried employee implementation
├── HourlyEmployee.java                 # Hourly employee implementation
├── PayrollConstants.java               # Tax rates and constants
├── PayrollCalculator.java              # Calculation engine
├── DataManager.java                    # Data persistence
└── README.md                           # Documentation
```

## 💰 Payroll Components

### For Salaried Employees
| Component | Calculation |
|-----------|-------------|
| Gross Pay | Basic Salary |
| HRA | 15% of Gross Pay |
| Social Security | 5% of Gross Pay |
| Health Tax | 10% of Gross Pay |
| Net Pay | Gross + Allowances - Deductions |

### For Hourly Employees
| Component | Calculation |
|-----------|-------------|
| Gross Pay | Hourly Rate × Hours Worked |
| Bonus | Flat $50 |
| Social Security | 5% of Gross Pay |
| Health Tax | 10% of Gross Pay |
| Net Pay | Gross + Bonus + Allowances - Deductions |

## 📊 Reports Available

- **Pay Slip**: Detailed breakdown for individual employee
- **Payroll Register**: List of all processed payrolls
- **Tax Report**: Tax deduction summary
- **Department Summary**: Department-wise payroll analysis
- **Annual Report**: Year-end summary with totals

## 🔒 Security Features

- Password complexity requirements
- Session timeout after inactivity
- Encrypted data storage option
- Audit logging for all transactions
- Role-based permissions

## 🤝 Contributing

We welcome contributions! To contribute:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/Enhancement`)
3. Commit changes (`git commit -m 'Add Enhancement'`)
4. Push to branch (`git push origin feature/Enhancement`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License.

## 👤 Author

Developed with ❤️ by Aakash

## 🐛 Known Issues

- Large employee databases (>1000) may need pagination
- Ensure sufficient memory for batch processing

## 🔮 Future Enhancements

- [ ] Database integration (MySQL/PostgreSQL)
- [ ] Direct bank transfer integration
- [ ] Tax form generation (W-2, 1099)
- [ ] Employee self-service portal
- [ ] Leave management integration
- [ ] Overtime calculation rules
- [ ] Multi-currency support
- [ ] Biometric attendance integration
- [ ] Mobile app for pay slip access
- [ ] Advanced analytics dashboard
- [ ] Compliance reporting for different regions
