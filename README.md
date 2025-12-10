

import sys
import os
from database import DatabaseManager
from gui import StudentManagementGUI
from utils import ErrorHandler

def main():
  
    print("=" * 70)
    print("STUDENT INFORMATION MANAGEMENT SYSTEM")
    print("Batangas State University - College of Informatics and Computing Sciences")
    print("SDG 4: Quality Education")
    print("=" * 70)
    print("\nInitializing application...")
    
    try:
        
        print("📊 Initializing database...")
        db_manager = DatabaseManager()
        
        
        print("🖥️  Starting graphical interface...")
        app = StudentManagementGUI(db_manager)
        
        print("✅ Application started successfully!")
        print("\n" + "=" * 70)
        print("Application Features:")
        print("1. Complete CRUD operations for student records")
        print("2. SDG 4: Quality Education tracking and analytics")
        print("3. Course management with SDG alignment")
        print("4. Comprehensive reporting system")
        print("5. Error handling and data validation")
        print("=" * 70)
        
        
        app.run()
        
    except Exception as e:
        print(f"\n❌ Error starting application: {str(e)}")
        error_msg = ErrorHandler.handle_database_error(e)
        print(f"   Details: {error_msg}")
        
        
        try:
            import sqlite3
            conn = sqlite3.connect("student_management.db")
            print("✅ Database file created successfully")
            conn.close()
            print("\nPlease restart the application.")
        except:
            print("\nUnable to create database. Please check file permissions.")
        
        input("\nPress Enter to exit...")
        sys.exit(1)
    
    finally:
        
        try:
            if 'db_manager' in locals():
                db_manager.close_connection()
                print("\nDatabase connection closed.")
        except:
            pass
        
        print("\nThank you for using the Student Information Management System!")
        print("Promoting SDG 4: Quality Education for All")

if __name__ == "__main__":
    main()
