# Dataverse Data Models

This document outlines the Swift structures required to mirror the Dataverse tables used in the Clockinator PowerApp.

## Users
```swift
struct DataverseUser: Codable, Identifiable {
    let id: UUID // Logical Name: systemuserid
    let fullName: String // Logical Name: fullname
    let firstName: String // Logical Name: firstname
    let esyStartTime: String? // Logical Name: case_esystarttime
    let esyEndTime: String?   // Logical Name: case_esyendtime
    
    // Lookup to Employees table
    let employeeId: UUID? 

    enum CodingKeys: String, CodingKey {
        case id = "systemuserid"
        case fullName = "fullname"
        case firstName = "firstname"
        case esyStartTime = "case_esystarttime"
        case esyEndTime = "case_esyendtime"
        case employeeId = "_case_employee_value"
    }
}
```
## Employees
```swift
struct Employee: Codable, Identifiable {
    let id: UUID // Logical Name: case_employeeid
    let firstName: String // Logical Name: case_firstname
    let lastName: String // Logical Name: case_lastname
    let name: String // Logical Name: case_name
    
    // Lookups to Employee Files
    let currentYearESYFileId: UUID?
    let currentEmployeeFileId: UUID?

    enum CodingKeys: String, CodingKey {
        case id = "case_employeeid"
        case firstName = "case_firstname"
        case lastName = "case_lastname"
        case name = "case_name"
        case currentYearESYFileId = "_case_currentyearesyfile_value"
        case currentEmployeeFileId = "_case_currentemployeefile_value"
    }
}
```
## Employee Files
```swift
struct EmployeeFile: Codable, Identifiable {
    let id: UUID // Logical Name: case_employeefileid
    let year: String? // Logical Name: case_year
    
    enum CodingKeys: String, CodingKey {
        case id = "case_employeefileid"
        case year = "case_year"
    }
}
```
## Years
```swift
struct SchoolYear: Codable, Identifiable {
    let id: UUID // Logical Name: case_yearid
    let name: String // Logical Name: case_name (e.g., "2024-2025")
    
    enum CodingKeys: String, CodingKey {
        case id = "case_yearid"
        case name = "case_name"
    }
}
```
## Clocks
```swift
import Foundation

struct Clock: Codable, Identifiable {
    /// Logical Name: case_clockid
    var id: UUID? 
    
    /// Logical Name: case_name 
    /// Standard format used in-app: [Employee Name] + [Type] + [Timestamp]
    var name: String 
    
    /// Logical Name: case_date
    var dateTime: Date 
    
    /// Logical Name: case_type (Dataverse OptionSet)
    var type: ClockType 
    
    // MARK: - Lookups
    
    /// Logical Name: _ownerid_value
    var ownerId: UUID 
    
    /// Logical Name: case_EmployeeFile
    var employeeFileId: UUID 
    
    // MARK: - Enums
    
    enum ClockType: Int, Codable {
        case clockIn = 123450000  // Placeholder: Replace with your actual Dataverse Value
        case clockOut = 123450001 // Placeholder: Replace with your actual Dataverse Value
    }

    enum CodingKeys: String, CodingKey {
        case id = "case_clockid"
        case name = "case_name"
        case dateTime = "case_date"
        case type = "case_type"
        case ownerId = "_ownerid_value"
        case employeeFileId = "case_EmployeeFile"
    }
}
```