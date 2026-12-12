# Sustainable-forest-management
# Collection 1: List of enrolled student IDs (order matters for registration)
student_ids = [101, 102, 103, 104, 101]  # Note: 101 appears twice
print(&quot;student_ids:&quot;, student_ids)
print(&quot;Type:&quot;, type(student_ids))
print()

# Collection 2: Unique course codes (no duplicates, order doesn&#x27;t matter)
course_codes = {&#x27;CS101&#x27;, &#x27;MATH201&#x27;, &#x27;ENG102&#x27;, &#x27;CS101&#x27;}  # Note: CS101 appears twice
print(&quot;course_codes:&quot;, course_codes)
print(&quot;Type:&quot;, type(course_codes))
print()

# Collection 3: Grade lookup by student ID
grades = {101: &#x27;A&#x27;, 102: &#x27;B&#x27;, 103: &#x27;A-&#x27;, 104: &#x27;C+&#x27;}
print(&quot;grades:&quot;, grades)
print(&quot;Type:&quot;, type(grades))
print()

# Quick inspection
print(&quot;Is 102 in student_ids?&quot;, 102 in student_ids)
print(&quot;Is 102 in course_codes?&quot;, 102 in course_codes)
print(&quot;Grade for student 101:&quot;, grades[101])