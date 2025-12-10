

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

  """
Graphical User Interface for Student Information Management System
Built with Tkinter
"""

import tkinter as tk
from tkinter import ttk, messagebox, scrolledtext
from datetime import datetime
from typing import Optional, Callable
from models import Student
from utils import InputValidator, SDGCalculator, ValidationError

class StudentManagementGUI:
    """Main GUI class for Student Information Management System"""
    
    def __init__(self, db_manager):
        """
        Initialize the GUI
        
        Args:
            db_manager: DatabaseManager instance
        """
        self.db = db_manager
        self.root = tk.Tk()
        self.root.title("Student Information Management System - SDG 4: Quality Education")
        self.root.geometry("1200x700")
        
        self.setup_styles()
        self.setup_ui()
        
    def setup_styles(self):
        style = ttk.Style()
        style.theme_use('clam')
        
        self.colors = {
            'primary': '#2E86AB',
            'secondary': '#A23B72',
            'success': '#28A745',
            'warning': '#FFC107',
            'danger': '#DC3545',
            'light': '#F8F9FA',
            'dark': '#343A40',
            'sdg_green': '#4CAF50'
        }
        
        style.configure('Title.TLabel', font=('Arial', 16, 'bold'))
        style.configure('Header.TLabel', font=('Arial', 12, 'bold'))
        style.configure('Sdg.TButton', background=self.colors['sdg_green'], foreground='white')
        
    def setup_ui(self):
        notebook = ttk.Notebook(self.root)
        notebook.pack(fill='both', expand=True, padx=10, pady=10)
        
        self.student_tab = ttk.Frame(notebook)
        self.courses_tab = ttk.Frame(notebook)
        self.sdg_tab = ttk.Frame(notebook)
        self.reports_tab = ttk.Frame(notebook)
        
        notebook.add(self.student_tab, text='📊 Student Management')
        notebook.add(self.courses_tab, text='📚 Courses')
        notebook.add(self.sdg_tab, text='🎯 SDG 4 Dashboard')
        notebook.add(self.reports_tab, text='📈 Reports & Analytics')
        
        self.setup_student_tab()
        self.setup_courses_tab()
        self.setup_sdg_tab()
        self.setup_reports_tab()
        
        self.setup_status_bar()
        
    def setup_student_tab(self):
        main_frame = ttk.Frame(self.student_tab)
        main_frame.pack(fill='both', expand=True, padx=10, pady=10)
        
        form_frame = ttk.LabelFrame(main_frame, text="Student Information", padding=10)
        form_frame.grid(row=0, column=0, sticky='nsew', padx=(0, 10))
        
        fields = [
            ('student_id', 'Student ID:', 'STU001'),
            ('first_name', 'First Name:', ''),
            ('last_name', 'Last Name:', ''),
            ('email', 'Email:', ''),
            ('phone', 'Phone:', ''),
            ('age', 'Age:', ''),
            ('course', 'Course:', ''),
            ('year_level', 'Year Level:', ''),
            ('gpa', 'GPA:', ''),
            ('enrollment_date', 'Enrollment Date:', datetime.now().strftime('%Y-%m-%d')),
            ('status', 'Status:', 'Active')
        ]
        
        self.entries = {}
        for i, (field_name, label_text, default_value) in enumerate(fields):
            ttk.Label(form_frame, text=label_text).grid(row=i, column=0, sticky='w', pady=2)
            entry = ttk.Entry(form_frame)
            entry.insert(0, default_value)
            entry.grid(row=i, column=1, sticky='ew', pady=2, padx=(5, 0))
            self.entries[field_name] = entry
        
        ttk.Label(form_frame, text="SDG Contributions:").grid(row=len(fields), column=0, sticky='nw', pady=2)
        self.sdg_contributions_text = scrolledtext.ScrolledText(form_frame, height=4, width=30)
        self.sdg_contributions_text.grid(row=len(fields), column=1, sticky='ew', pady=2, padx=(5, 0))
        
        button_frame = ttk.Frame(form_frame)
        button_frame.grid(row=len(fields)+1, column=0, columnspan=2, pady=10)
        
        ttk.Button(button_frame, text="➕ Add Student", 
                  command=self.add_student).pack(side='left', padx=2)
        ttk.Button(button_frame, text="🔍 Search", 
                  command=self.search_students).pack(side='left', padx=2)
        ttk.Button(button_frame, text="✏️ Update", 
                  command=self.update_student).pack(side='left', padx=2)
        ttk.Button(button_frame, text="🗑️ Delete", 
                  command=self.delete_student).pack(side='left', padx=2)
        ttk.Button(button_frame, text="🔄 Clear", 
                  command=self.clear_form).pack(side='left', padx=2)
        
        list_frame = ttk.LabelFrame(main_frame, text="Student Records", padding=10)
        list_frame.grid(row=0, column=1, sticky='nsew')
        
        columns = ('ID', 'Name', 'Course', 'Year', 'GPA', 'Status', 'SDG Score')
        self.tree = ttk.Treeview(list_frame, columns=columns, show='headings', height=20)
        
        for col in columns:
            self.tree.heading(col, text=col)
            self.tree.column(col, width=100)
        
        scrollbar = ttk.Scrollbar(list_frame, orient='vertical', command=self.tree.yview)
        self.tree.configure(yscrollcommand=scrollbar.set)
        
        self.tree.pack(side='left', fill='both', expand=True)
        scrollbar.pack(side='right', fill='y')
        
        self.tree.bind('<<TreeviewSelect>>', self.on_student_select)
        
        main_frame.columnconfigure(0, weight=1)
        main_frame.columnconfigure(1, weight=2)
        
        self.load_students()
        
    def setup_courses_tab(self):
        frame = ttk.Frame(self.courses_tab, padding=20)
        frame.pack(fill='both', expand=True)
        
        ttk.Label(frame, text="Course Management", 
                 font=('Arial', 14, 'bold')).pack(pady=(0, 20))
        
        form_frame = ttk.LabelFrame(frame, text="Course Information", padding=10)
        form_frame.pack(fill='x', pady=(0, 20))
        
        course_fields = [
            ('course_code', 'Course Code:'),
            ('course_name', 'Course Name:'),
            ('credits', 'Credits:'),
            ('sdg_alignment', 'SDG Alignment:'),
            ('instructor', 'Instructor:'),
            ('semester', 'Semester:')
        ]
        
        self.course_entries = {}
        for i, (field_name, label_text) in enumerate(course_fields):
            row_frame = ttk.Frame(form_frame)
            row_frame.pack(fill='x', pady=2)
            
            ttk.Label(row_frame, text=label_text, width=15).pack(side='left')
            entry = ttk.Entry(row_frame)
            entry.pack(side='left', fill='x', expand=True, padx=(5, 0))
            self.course_entries[field_name] = entry
        
        ttk.Label(form_frame, text="Description:").pack(anchor='w', pady=(5, 0))
        self.course_description = scrolledtext.ScrolledText(form_frame, height=4)
        self.course_description.pack(fill='x', pady=(2, 0))
        
        button_frame = ttk.Frame(form_frame)
        button_frame.pack(pady=10)
        
        ttk.Button(button_frame, text="Add Course", 
                  command=self.add_course).pack(side='left', padx=5)
        ttk.Button(button_frame, text="Clear", 
                  command=self.clear_course_form).pack(side='left', padx=5)
        
        list_frame = ttk.LabelFrame(frame, text="Available Courses", padding=10)
        list_frame.pack(fill='both', expand=True)
        
        columns = ('Code', 'Name', 'Credits', 'SDG Alignment', 'Instructor')
        self.course_tree = ttk.Treeview(list_frame, columns=columns, show='headings', height=10)
        
        for col in columns:
            self.course_tree.heading(col, text=col)
            self.course_tree.column(col, width=120)
        
        scrollbar = ttk.Scrollbar(list_frame, orient='vertical', command=self.course_tree.yview)
        self.course_tree.configure(yscrollcommand=scrollbar.set)
        
        self.course_tree.pack(side='left', fill='both', expand=True)
        scrollbar.pack(side='right', fill='y')
        
        self.load_courses()
        
    def setup_sdg_tab(self):
        frame = ttk.Frame(self.sdg_tab, padding=20)
        frame.pack(fill='both', expand=True)
        
        header_frame = ttk.Frame(frame)
        header_frame.pack(fill='x', pady=(0, 20))
        
        ttk.Label(header_frame, text="🎯 SDG 4: Quality Education Dashboard", 
                 font=('Arial', 16, 'bold'), foreground=self.colors['sdg_green']).pack()
        ttk.Label(header_frame, text="Ensure inclusive and equitable quality education and promote lifelong learning opportunities for all",
                 font=('Arial', 10)).pack()
        
        stats_frame = ttk.LabelFrame(frame, text="Quality Education Statistics", padding=15)
        stats_frame.pack(fill='x', pady=(0, 20))
        
        self.stats_labels = {}
        stats_grid = ttk.Frame(stats_frame)
        stats_grid.pack()
        
        stats_data = [
            ('Total Students', '0'),
            ('Average GPA', '0.00'),
            ('SDG Aligned Courses', '0'),
            ('High Impact Students', '0')
        ]
        
        for i, (label, value) in enumerate(stats_data):
            stat_frame = ttk.Frame(stats_grid)
            stat_frame.grid(row=i//2, column=i%2, padx=20, pady=10, sticky='w')
            
            ttk.Label(stat_frame, text=label, font=('Arial', 9)).pack(anchor='w')
            value_label = ttk.Label(stat_frame, text=value, 
                                   font=('Arial', 14, 'bold'),
                                   foreground=self.colors['primary'])
            value_label.pack(anchor='w')
            self.stats_labels[label] = value_label
        
        activities_frame = ttk.LabelFrame(frame, text="SDG 4 Activities", padding=15)
        activities_frame.pack(fill='both', expand=True)
        
        form_frame = ttk.Frame(activities_frame)
        form_frame.pack(fill='x', pady=(0, 10))
        
        activity_fields = [
            ('activity_name', 'Activity Name:'),
            ('activity_type', 'Type:'),
            ('target_audience', 'Target Audience:'),
            ('date', 'Date:'),
            ('participants', 'Participants:'),
            ('impact_score', 'Impact Score:')
        ]
        
        self.activity_entries = {}
        for i, (field_name, label_text) in enumerate(activity_fields):
            row_frame = ttk.Frame(form_frame)
            row_frame.grid(row=i//2, column=i%2, sticky='ew', padx=5, pady=2)
            
            ttk.Label(row_frame, text=label_text, width=15).pack(side='left')
            entry = ttk.Entry(row_frame, width=20)
            entry.pack(side='left', fill='x', expand=True)
            self.activity_entries[field_name] = entry
        
        ttk.Label(form_frame, text="Description:").grid(row=3, column=0, sticky='w', pady=(5, 0))
        self.activity_desc = scrolledtext.ScrolledText(form_frame, height=3, width=40)
        self.activity_desc.grid(row=3, column=1, sticky='ew', pady=(5, 0))
        
        button_frame = ttk.Frame(form_frame)
        button_frame.grid(row=4, column=0, columnspan=2, pady=10)
        
        ttk.Button(button_frame, text="➕ Add Activity", 
                  command=self.add_sdg_activity, 
                  style='Sdg.TButton').pack(side='left', padx=5)
        
        list_frame = ttk.Frame(activities_frame)
        list_frame.pack(fill='both', expand=True)
        
        columns = ('Activity', 'Type', 'Date', 'Participants', 'Impact')
        self.activity_tree = ttk.Treeview(list_frame, columns=columns, show='headings', height=8)
        
        for col in columns:
            self.activity_tree.heading(col, text=col)
            self.activity_tree.column(col, width=120)
        
        scrollbar = ttk.Scrollbar(list_frame, orient='vertical', command=self.activity_tree.yview)
        self.activity_tree.configure(yscrollcommand=scrollbar.set)
        
        self.activity_tree.pack(side='left', fill='both', expand=True)
        scrollbar.pack(side='right', fill='y')
        
        self.load_sdg_statistics()
        
    def setup_reports_tab(self):
        frame = ttk.Frame(self.reports_tab, padding=20)
        frame.pack(fill='both', expand=True)
        
        ttk.Label(frame, text="📊 Educational Analytics & Reports", 
                 font=('Arial', 16, 'bold')).pack(pady=(0, 20))
        
        report_notebook = ttk.Notebook(frame)
        report_notebook.pack(fill='both', expand=True)
        
        academic_frame = ttk.Frame(report_notebook)
        report_notebook.add(academic_frame, text='Academic Performance')
        
        ttk.Label(academic_frame, text="GPA Distribution", 
                 font=('Arial', 12, 'bold')).pack(pady=10)
        
        self.gpa_text = scrolledtext.ScrolledText(academic_frame, height=10)
        self.gpa_text.pack(fill='both', expand=True, padx=10, pady=10)
        self.gpa_text.insert('1.0', "GPA statistics will be displayed here...")
        
        sdg_frame = ttk.Frame(report_notebook)
        report_notebook.add(sdg_frame, text='SDG Impact')
        
        ttk.Label(sdg_frame, text="SDG 4 Impact Analysis", 
                 font=('Arial', 12, 'bold')).pack(pady=10)
        
        self.sdg_report_text = scrolledtext.ScrolledText(sdg_frame, height=15)
        self.sdg_report_text.pack(fill='both', expand=True, padx=10, pady=10)
        
        button_frame = ttk.Frame(frame)
        button_frame.pack(pady=10)
        
        ttk.Button(button_frame, text="📄 Generate Academic Report", 
                  command=self.generate_academic_report).pack(side='left', padx=5)
        ttk.Button(button_frame, text="📊 Generate SDG Report", 
                  command=self.generate_sdg_report).pack(side='left', padx=5)
        
    def setup_status_bar(self):
        self.status_bar = ttk.Label(self.root, text="Ready", 
                                   relief='sunken', anchor='w')
        self.status_bar.pack(side='bottom', fill='x')
    
    def load_students(self):
        for item in self.tree.get_children():
            self.tree.delete(item)
        
        students = self.db.read_students()
        
        for student in students:
            values = (
                student['student_id'],
                f"{student['first_name']} {student['last_name']}",
                student['course'],
                student['year_level'],
                student['gpa'] or 'N/A',
                student['status'],
                student['sdg_impact_score'] or '0'
            )
            self.tree.insert('', 'end', values=values)
    
    def add_student(self):
        try:
            student_data = {}
            for field, entry in self.entries.items():
                value = entry.get().strip()
                if value:
                    if field in ['age', 'year_level']:
                        value = int(value)
                    elif field == 'gpa':
                        value = float(value)
                    student_data[field] = value
            
            sdg_contributions = self.sdg_contributions_text.get('1.0', 'end-1c').strip()
            if sdg_contributions:
                student_data['sdg_contributions'] = sdg_contributions
            
            required_fields = ['student_id', 'first_name', 'last_name', 'email', 'course']
            for field in required_fields:
                if field not in student_data or not student_data[field]:
                    raise ValidationError(f"{field.replace('_', ' ').title()} is required")
            
            if not InputValidator.validate_email(student_data['email']):
                raise ValidationError("Invalid email format")
            
            if not InputValidator.validate_student_id(student_data['student_id']):
                raise ValidationError("Student ID must start with 'STU' followed by numbers")
            
            if 'gpa' in student_data:
                if not InputValidator.validate_gpa(student_data['gpa']):
                    raise ValidationError("GPA must be between 0.0 and 4.0")
            
            activities_count = len(sdg_contributions.split('\n')) if sdg_contributions else 0
            sdg_score = SDGCalculator.calculate_sdg_impact(
                student_data.get('gpa', 0),
                sdg_contributions,
                activities_count
            )
            student_data['sdg_impact_score'] = sdg_score
            
            success, message = self.db.create_student(student_data)
            
            if success:
                messagebox.showinfo("Success", message)
                self.load_students()
                self.clear_form()
                self.update_status("Student added successfully")
            else:
                messagebox.showerror("Error", message)
                self.update_status(f"Error: {message}")
                
        except ValidationError as e:
            messagebox.showerror("Validation Error", str(e))
            self.update_status(f"Validation error: {str(e)}")
        except ValueError as e:
            messagebox.showerror("Input Error", "Please check numeric fields")
            self.update_status("Numeric field error")
        except Exception as e:
            messagebox.showerror("Error", f"An error occurred: {str(e)}")
            self.update_status(f"Error: {str(e)}")
    
    def search_students(self):
        self.load_students()
        self.update_status("Loaded all students")
    
    def update_student(self):
        selection = self.tree.selection()
        if not selection:
            messagebox.showwarning("Warning", "Please select a student to update")
            return
        
        try:
            item = self.tree.item(selection[0])
            student_id = item['values'][0]
            
            update_data = {}
            for field, entry in self.entries.items():
                value = entry.get().strip()
                if value:
                    if field in ['age', 'year_level']:
                        value = int(value)
                    elif field == 'gpa':
                        value = float(value)
                    update_data[field] = value
            
            sdg_contributions = self.sdg_contributions_text.get('1.0', 'end-1c').strip()
            if sdg_contributions:
                update_data['sdg_contributions'] = sdg_contributions
            
            if 'gpa' in update_data or sdg_contributions:
                activities_count = len(sdg_contributions.split('\n')) if sdg_contributions else 0
                sdg_score = SDGCalculator.calculate_sdg_impact(
                    update_data.get('gpa', 0),
                    sdg_contributions,
                    activities_count
                )
                update_data['sdg_impact_score'] = sdg_score
            
            success, message = self.db.update_student(student_id, update_data)
            
            if success:
                messagebox.showinfo("Success", message)
                self.load_students()
                self.clear_form()
                self.update_status("Student updated successfully")
            else:
                messagebox.showerror("Error", message)
                self.update_status(f"Error: {message}")
                
        except Exception as e:
            messagebox.showerror("Error", f"An error occurred: {str(e)}")
            self.update_status(f"Error: {str(e)}")
    
    def delete_student(self):
        selection = self.tree.selection()
        if not selection:
            messagebox.showwarning("Warning", "Please select a student to delete")
            return
        
        if not messagebox.askyesno("Confirm", "Are you sure you want to delete this student?"):
            return
        
        try:
            item = self.tree.item(selection[0])
            student_id = item['values'][0]
            
            success, message = self.db.delete_student(student_id)
            
            if success:
                messagebox.showinfo("Success", message)
                self.load_students()
                self.clear_form()
                self.update_status("Student deleted successfully")
            else:
                messagebox.showerror("Error", message)
                self.update_status(f"Error: {message}")
                
        except Exception as e:
            messagebox.showerror("Error", f"An error occurred: {str(e)}")
            self.update_status(f"Error: {str(e)}")
    
    def on_student_select(self, event):
        selection = self.tree.selection()
        if not selection:
            return
        
        item = self.tree.item(selection[0])
        student_id = item['values'][0]
        
        students = self.db.read_students({'student_id': student_id})
        if students:
            student = students[0]
            
            for field, entry in self.entries.items():
                if field in student and student[field] is not None:
                    entry.delete(0, 'end')
                    entry.insert(0, str(student[field]))
                else:
                    entry.delete(0, 'end')
            
            self.sdg_contributions_text.delete('1.0', 'end')
            if student.get('sdg_contributions'):
                self.sdg_contributions_text.insert('1.0', student['sdg_contributions'])
    
    def clear_form(self):
        for entry in self.entries.values():
            entry.delete(0, 'end')
        self.sdg_contributions_text.delete('1.0', 'end')
        
        self.entries['enrollment_date'].insert(0, datetime.now().strftime('%Y-%m-%d'))
        self.entries['status'].insert(0, 'Active')
        self.update_status("Form cleared")
    
    def add_course(self):
        try:
            course_data = {}
            for field, entry in self.course_entries.items():
                value = entry.get().strip()
                if value:
                    if field == 'credits':
                        value = int(value)
                    course_data[field] = value
            
            description = self.course_description.get('1.0', 'end-1c').strip()
            if description:
                course_data['description'] = description
            
            if 'course_code' not in course_data:
                raise ValidationError("Course code is required")
            if 'course_name' not in course_data:
                raise ValidationError("Course name is required")

            success, message = self.db.add_course(course_data)
            
            if success:
                messagebox.showinfo("Success", message)
                self.load_courses()
                self.clear_course_form()
                self.update_status("Course added successfully")
            else:
                messagebox.showerror("Error", message)
                self.update_status(f"Error: {message}")
                
        except Exception as e:
            messagebox.showerror("Error", f"An error occurred: {str(e)}")
            self.update_status(f"Error: {str(e)}")
    
    def load_courses(self):
        try:
            for item in self.course_tree.get_children():
                self.course_tree.delete(item)
            
            courses = [
                ('CS101', 'Introduction to Programming', 3, 'SDG 4, SDG 9', 'Dr. Smith'),
                ('EDU201', 'Educational Psychology', 3, 'SDG 4', 'Prof. Johnson'),
                ('MATH101', 'Calculus I', 4, 'SDG 4', 'Dr. Williams')
            ]
            
            for course in courses:
                self.course_tree.insert('', 'end', values=course)
                
        except Exception as e:
            self.update_status(f"Error loading courses: {str(e)}")
    
    def clear_course_form(self):
        for entry in self.course_entries.values():
            entry.delete(0, 'end')
        self.course_description.delete('1.0', 'end')
        self.update_status("Course form cleared")
    
    def load_sdg_statistics(self):
        try:
            stats = self.db.get_sdg_statistics()
            
            self.stats_labels['Total Students'].config(
                text=str(stats.get('active_students', 0))
            )
            self.stats_labels['Average GPA'].config(
                text=str(stats.get('average_gpa', '0.00'))
            )
            self.stats_labels['SDG Aligned Courses'].config(
                text=str(stats.get('sdg_aligned_courses', 0))
            )
            
            high_impact = stats.get('sdg_impact_distribution', {}).get('High Impact', 0)
            self.stats_labels['High Impact Students'].config(
                text=str(high_impact)
            )
            
        except Exception as e:
            self.update_status(f"Error loading SDG statistics: {str(e)}")
    
    def add_sdg_activity(self):
        try:
            activity_data = {}
            for field, entry in self.activity_entries.items():
                value = entry.get().strip()
                if value:
                    if field == 'participants':
                        value = int(value)
                    elif field == 'impact_score':
                        value = int(value)
                    activity_data[field] = value
            
            description = self.activity_desc.get('1.0', 'end-1c').strip()
            if description:
                activity_data['description'] = description
            
            if 'activity_name' not in activity_data:
                raise ValidationError("Activity name is required")
            
            values = (
                activity_data.get('activity_name', ''),
                activity_data.get('activity_type', ''),
                activity_data.get('date', ''),
                activity_data.get('participants', 0),
                activity_data.get('impact_score', 0)
            )
            self.activity_tree.insert('', 'end', values=values)
            
            for entry in self.activity_entries.values():
                entry.delete(0, 'end')
            self.activity_desc.delete('1.0', 'end')
            
            messagebox.showinfo("Success", "SDG activity added")
            self.update_status("SDG activity added successfully")
            
        except Exception as e:
            messagebox.showerror("Error", f"An error occurred: {str(e)}")
            self.update_status(f"Error: {str(e)}")
    
    def generate_academic_report(self):
        try:
            students = self.db.read_students()
            
            report = "=== ACADEMIC PERFORMANCE REPORT ===\n\n"
            report += f"Total Students: {len(students)}\n"
            report += f"Report Generated: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}\n\n"
            
            gpas = [s.get('gpa', 0) for s in students if s.get('gpa')]
            if gpas:
                avg_gpa = sum(gpas) / len(gpas)
                max_gpa = max(gpas)
                min_gpa = min(gpas)
                
                report += "GPA Statistics:\n"
                report += f"  Average GPA: {avg_gpa:.2f}\n"
                report += f"  Highest GPA: {max_gpa:.2f}\n"
                report += f"  Lowest GPA: {min_gpa:.2f}\n\n"
            
            courses = {}
            for student in students:
                course = student.get('course', 'Undeclared')
                courses[course] = courses.get(course, 0) + 1
            
            report += "Course Distribution:\n"
            for course, count in sorted(courses.items()):
                report += f"  {course}: {count} students\n"
            
            self.gpa_text.delete('1.0', 'end')
            self.gpa_text.insert('1.0', report)
            self.update_status("Academic report generated")
            
        except Exception as e:
            self.update_status(f"Error generating report: {str(e)}")
    
    def generate_sdg_report(self):
        try:
            stats = self.db.get_sdg_statistics()
            students = self.db.read_students()
            
            report = "=== SDG 4: QUALITY EDUCATION IMPACT REPORT ===\n\n"
            report += f"Report Date: {datetime.now().strftime('%Y-%m-%d')}\n"
            report += f"Institution: Batangas State University\n\n"
            
            report += "OVERALL STATISTICS:\n"
            report += f"  Active Students: {stats.get('active_students', 0)}\n"
            report += f"  Average GPA: {stats.get('average_gpa', '0.00')}\n"
            report += f"  SDG-Aligned Courses: {stats.get('sdg_aligned_courses', 0)}\n\n"
            
            report += "SDG IMPACT DISTRIBUTION:\n"
            impact_dist = stats.get('sdg_impact_distribution', {})
            for level, count in impact_dist.items():
                percentage = (count / max(stats.get('active_students', 1), 1)) * 100
                report += f"  {level}: {count} students ({percentage:.1f}%)\n"
            
            report += "\nRECOMMENDATIONS FOR SDG 4:\n"
            report += "1. Increase SDG-aligned course offerings\n"
            report += "2. Organize more educational outreach programs\n"
            report += "3. Implement peer tutoring programs\n"
            report += "4. Enhance digital learning resources\n"
            report += "5. Promote inclusive education practices\n"
            
            self.sdg_report_text.delete('1.0', 'end')
            self.sdg_report_text.insert('1.0', report)
            self.update_status("SDG report generated")
            
        except Exception as e:
            self.update_status(f"Error generating SDG report: {str(e)}")
    
    def update_status(self, message: str):
        self.status_bar.config(text=f"Status: {message}")
    
    def run(self):
        self.root.mainloop()

    import sqlite3
import logging
from datetime import datetime
from typing import List, Dict, Optional, Tuple

logging.basicConfig(level=logging.INFO, format='%(asctime)s - %(levelname)s - %(message)s')
logger = logging.getLogger(__name__)

class DatabaseManager:
    
    def __init__(self, db_name: str = "student_management.db"):
        self.db_name = db_name
        self.connection = None
        self._initialize_database()
        
    def _initialize_database(self):
        try:
            self.connection = sqlite3.connect(self.db_name)
            cursor = self.connection.cursor()
            
            cursor.execute('''
                CREATE TABLE IF NOT EXISTS students (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    student_id TEXT UNIQUE NOT NULL,
                    first_name TEXT NOT NULL,
                    last_name TEXT NOT NULL,
                    email TEXT UNIQUE NOT NULL,
                    phone TEXT,
                    age INTEGER,
                    course TEXT NOT NULL,
                    year_level INTEGER,
                    gpa REAL,
                    enrollment_date TEXT,
                    status TEXT DEFAULT 'Active',
                    sdg_impact_score INTEGER DEFAULT 0,
                    sdg_contributions TEXT,
                    created_at TEXT DEFAULT CURRENT_TIMESTAMP
                )
            ''')
            
            cursor.execute('''
                CREATE TABLE IF NOT EXISTS courses (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    course_code TEXT UNIQUE NOT NULL,
                    course_name TEXT NOT NULL,
                    credits INTEGER,
                    sdg_alignment TEXT,
                    description TEXT,
                    instructor TEXT,
                    semester TEXT
                )
            ''')
            
            cursor.execute('''
                CREATE TABLE IF NOT EXISTS academic_records (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    student_id TEXT,
                    course_code TEXT,
                    grade TEXT,
                    semester TEXT,
                    academic_year TEXT,
                    sdg_relevance INTEGER,
                    FOREIGN KEY (student_id) REFERENCES students (student_id),
                    FOREIGN KEY (course_code) REFERENCES courses (course_code)
                )
            ''')
            
            cursor.execute('''
                CREATE TABLE IF NOT EXISTS sdg_activities (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    activity_name TEXT NOT NULL,
                    activity_type TEXT,
                    description TEXT,
                    target_audience TEXT,
                    date_conducted TEXT,
                    participants_count INTEGER,
                    sdg_goal TEXT DEFAULT 'SDG 4: Quality Education',
                    impact_score INTEGER
                )
            ''')
            
            self.connection.commit()
            logger.info("Database initialized successfully")
            
        except sqlite3.Error as e:
            logger.error(f"Database initialization error: {e}")
            raise
            
    def create_student(self, student_data: Dict) -> Tuple[bool, str]:
        try:
            cursor = self.connection.cursor()
            
            columns = ', '.join(student_data.keys())
            placeholders = ', '.join(['?' for _ in student_data])
            query = f"INSERT INTO students ({columns}) VALUES ({placeholders})"
            
            cursor.execute(query, tuple(student_data.values()))
            self.connection.commit()
            
            logger.info(f"Student created: {student_data.get('student_id')}")
            return True, "Student created successfully"
            
        except sqlite3.IntegrityError as e:
            error_msg = str(e)
            if "UNIQUE constraint failed" in error_msg:
                if "email" in error_msg:
                    return False, "Email already exists"
                elif "student_id" in error_msg:
                    return False, "Student ID already exists"
            return False, f"Database error: {error_msg}"
        except Exception as e:
            logger.error(f"Error creating student: {e}")
            return False, f"Error creating student: {str(e)}"
    
    def read_students(self, filters: Dict = None) -> List[Dict]:
        try:
            cursor = self.connection.cursor()
            query = "SELECT * FROM students WHERE 1=1"
            params = []
            
            if filters:
                for key, value in filters.items():
                    query += f" AND {key} = ?"
                    params.append(value)
            
            cursor.execute(query, params)
            columns = [description[0] for description in cursor.description]
            students = [dict(zip(columns, row)) for row in cursor.fetchall()]
            
            return students
            
        except Exception as e:
            logger.error(f"Error reading students: {e}")
            return []
    
    def update_student(self, student_id: str, update_data: Dict) -> Tuple[bool, str]:
        try:
            cursor = self.connection.cursor()
            
            set_clause = ', '.join([f"{key} = ?" for key in update_data.keys()])
            query = f"UPDATE students SET {set_clause} WHERE student_id = ?"
            
            params = list(update_data.values()) + [student_id]
            cursor.execute(query, params)
            
            if cursor.rowcount == 0:
                return False, "Student not found"
            
            self.connection.commit()
            logger.info(f"Student updated: {student_id}")
            return True, "Student updated successfully"
            
        except sqlite3.Error as e:
            logger.error(f"Error updating student: {e}")
            return False, f"Database error: {str(e)}"
    
    def delete_student(self, student_id: str) -> Tuple[bool, str]:
        try:
            cursor = self.connection.cursor()
            
            cursor.execute("DELETE FROM academic_records WHERE student_id = ?", (student_id,))
            
            cursor.execute("DELETE FROM students WHERE student_id = ?", (student_id,))
            
            if cursor.rowcount == 0:
                return False, "Student not found"
            
            self.connection.commit()
            logger.info(f"Student deleted: {student_id}")
            return True, "Student deleted successfully"
            
        except sqlite3.Error as e:
            logger.error(f"Error deleting student: {e}")
            return False, f"Database error: {str(e)}"
    
    def add_course(self, course_data: Dict) -> Tuple[bool, str]:
        try:
            cursor = self.connection.cursor()
            
            columns = ', '.join(course_data.keys())
            placeholders = ', '.join(['?' for _ in course_data])
            query = f"INSERT INTO courses ({columns}) VALUES ({placeholders})"
            
            cursor.execute(query, tuple(course_data.values()))
            self.connection.commit()
            
            return True, "Course added successfully"
        except sqlite3.IntegrityError:
            return False, "Course code already exists"
        except Exception as e:
            return False, str(e)
    
    def get_sdg_statistics(self) -> Dict:
        try:
            cursor = self.connection.cursor()
            
            stats = {}
            
            cursor.execute("SELECT COUNT(*) FROM students WHERE status = 'Active'")
            stats['active_students'] = cursor.fetchone()[0]
            
            cursor.execute("SELECT AVG(gpa) FROM students WHERE gpa IS NOT NULL")
            stats['average_gpa'] = round(cursor.fetchone()[0] or 0, 2)
            
            cursor.execute('''
                SELECT 
                    CASE 
                        WHEN sdg_impact_score >= 80 THEN 'High Impact'
                        WHEN sdg_impact_score >= 60 THEN 'Medium Impact'
                        ELSE 'Low Impact'
                    END as impact_level,
                    COUNT(*) as count
                FROM students
                WHERE sdg_impact_score IS NOT NULL
                GROUP BY impact_level
            ''')
            stats['sdg_impact_distribution'] = dict(cursor.fetchall())
            
            cursor.execute("SELECT COUNT(*) FROM courses WHERE sdg_alignment LIKE '%SDG 4%'")
            stats['sdg_aligned_courses'] = cursor.fetchone()[0]
            
            return stats
            
        except Exception as e:
            logger.error(f"Error getting SDG statistics: {e}")
            return {}
    
    def close_connection(self):
        if self.connection:
            self.connection.close()
            logger.info("Database connection closed")

  """
Data models for Student Information Management System
"""

from dataclasses import dataclass
from typing import Optional
from datetime import datetime

@dataclass
class Student:
    """Student data model"""
    student_id: str
    first_name: str
    last_name: str
    email: str
    phone: Optional[str] = None
    age: Optional[int] = None
    course: str = ""
    year_level: int = 1
    gpa: Optional[float] = None
    enrollment_date: str = ""
    status: str = "Active"
    sdg_impact_score: int = 0
    sdg_contributions: str = ""
    
    def to_dict(self) -> dict:
        """Convert student object to dictionary"""
        return {
            'student_id': self.student_id,
            'first_name': self.first_name,
            'last_name': self.last_name,
            'email': self.email,
            'phone': self.phone,
            'age': self.age,
            'course': self.course,
            'year_level': self.year_level,
            'gpa': self.gpa,
            'enrollment_date': self.enrollment_date,
            'status': self.status,
            'sdg_impact_score': self.sdg_impact_score,
            'sdg_contributions': self.sdg_contributions
        }
    
    @classmethod
    def from_dict(cls, data: dict) -> 'Student':
        """Create student object from dictionary"""
        return cls(**data)

@dataclass
class Course:
    """Course data model with SDG alignment"""
    course_code: str
    course_name: str
    credits: int
    sdg_alignment: str
    description: str = ""
    instructor: str = ""
    semester: str = ""

@dataclass
class SDGActivity:
    """SDG Activity data model"""
    activity_name: str
    activity_type: str
    description: str
    target_audience: str
    date_conducted: str
    participants_count: int
    sdg_goal: str = "SDG 4: Quality Education"
    impact_score: int = 0

"""
Utility functions and error handling for Student Information Management System
"""

import re
from datetime import datetime
from typing import Optional, Tuple

class ValidationError(Exception):
    """Custom exception for validation errors"""
    pass

class InputValidator:
    """Validates user inputs"""
    
    @staticmethod
    def validate_email(email: str) -> bool:
        """Validate email format"""
        pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
        return bool(re.match(pattern, email))
    
    @staticmethod
    def validate_phone(phone: str) -> bool:
        """Validate phone number format"""
        pattern = r'^\+?1?\d{9,15}$'
        return bool(re.match(pattern, phone))
    
    @staticmethod
    def validate_student_id(student_id: str) -> bool:
        """Validate student ID format"""
        pattern = r'^STU\d{3,}$'
        return bool(re.match(pattern, student_id))
    
    @staticmethod
    def validate_gpa(gpa: float) -> bool:
        """Validate GPA range (0.0 to 4.0)"""
        return 0.0 <= gpa <= 4.0
    
    @staticmethod
    def validate_age(age: int) -> bool:
        """Validate age range"""
        return 16 <= age <= 60

class SDGCalculator:
    """Calculates SDG impact scores"""
    
    @staticmethod
    def calculate_sdg_impact(gpa: float, contributions: str, activities: int) -> int:
        """
        Calculate SDG impact score based on various factors
        
        Args:
            gpa (float): Student's GPA
            contributions (str): SDG contributions description
            activities (int): Number of SDG activities participated
            
        Returns:
            int: SDG impact score (0-100)
        """
        base_score = 0
        
        
        if gpa:
            base_score += int(gpa * 10)  
        
        
        if contributions:
            contribution_length = len(contributions.split())
            base_score += min(contribution_length * 2, 30)
        
        
        base_score += min(activities * 10, 30)
        
        return min(base_score, 100)
    
    @staticmethod
    def get_sdg_recommendations(impact_score: int) -> str:
        """Get recommendations based on SDG impact score"""
        if impact_score >= 80:
            return "Excellent! Keep up the great work in promoting quality education."
        elif impact_score >= 60:
            return "Good progress. Consider joining more educational outreach programs."
        else:
            return "Consider participating in SDG 4 activities to improve your impact score."

class ErrorHandler:
    """Handles application errors gracefully"""
    
    @staticmethod
    def handle_database_error(error: Exception) -> str:
        """Handle database-related errors"""
        error_messages = {
            "UNIQUE constraint failed": "Record already exists.",
            "FOREIGN KEY constraint failed": "Related record not found.",
            "no such table": "Database table not found. Please initialize the database."
        }
        
        error_str = str(error)
        for key, message in error_messages.items():
            if key in error_str:
                return message
        
        return "A database error occurred. Please try again."
    
    @staticmethod
    def handle_validation_error(error: ValidationError) -> str:
        """Handle validation errors"""
        return str(error)
    
    @staticmethod
    def log_error(error: Exception, context: str = ""):
        """Log errors with context"""
        print(f"ERROR [{context}]: {type(error).__name__}: {str(error)}")
