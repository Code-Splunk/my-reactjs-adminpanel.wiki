<html>
<body>
<!--StartFragment--><html><head></head><body>
<hr>
<h2><strong>Project Name:</strong> Donor Management System (DMS)</h2>
<p><strong>Version:</strong> 1.0<br>
<strong>Prepared By:</strong> Ali Naeem<br>
<strong>Date:</strong> [Insert Date]</p>
<hr>
<h3><strong>1. Project Overview</strong></h3>
<p>The Donor Management System (DMS) is a secure, user-friendly web application designed to simplify and automate donor management processes. The system enables administrators to manage donors, donations, staff, roles, and permissions while providing customizable dashboards, reporting tools, and robust security features such as two-factor authentication (2FA).</p>
<p><strong>Key Objectives:</strong></p>
<ul>
<li>Improve donor tracking and donation management.</li>
<li>Enhance staff and role management with granular permissions.</li>
<li>Provide secure and reliable authentication and authorization mechanisms.</li>
<li>Deliver real-time insights and reporting for better decision-making.</li>
</ul>
<hr>
<h3><strong>2. Scope of Work</strong></h3>
<h4><strong>Authentication &amp; Authorization</strong></h4>
<ul>
<li>Login functionality with email and password.</li>
<li>Two-Factor Authentication (2FA) via email verification.</li>
<li>Forgot Password and Password Reset workflows.</li>
<li>Role-based Access Control (RBAC) for permissions.</li>
</ul>
<h4><strong>Dashboard</strong></h4>
<ul>
<li>Customizable widgets for analytics and insights.</li>
<li>Activity log widget to track user actions.</li>
</ul>
<h4><strong>Donor Management</strong></h4>
<ul>
<li>Donors Page: Manage donor details with filters and search.</li>
<li>Donation List: View and track donations by donor.</li>
<li>Add/Edit Donation: Create or update donation records.</li>
</ul>
<h4><strong>Staff &amp; Roles Management</strong></h4>
<ul>
<li>Add, edit, and manage staff users.</li>
<li>Define roles with specific permissions.</li>
<li>Group permissions (e.g., View, Update, Delete) for simplicity.</li>
</ul>
<h4><strong>User Profile &amp; Settings</strong></h4>
<ul>
<li>Profile Page: Update user details, passwords, and preferences.</li>
<li>Global Settings: Manage system-level configurations like themes and notifications.</li>
</ul>
<h4><strong>Notifications</strong></h4>
<ul>
<li>Email Notifications for 2FA, password reset, and donation receipts.</li>
<li>In-app notifications for system events and user actions.</li>
</ul>
<h4><strong>Reporting</strong></h4>
<ul>
<li>Generate detailed donation and user activity reports.</li>
<li>Export reports in PDF/Excel format.</li>
</ul>
<h4><strong>General Features</strong></h4>
<ul>
<li>Logout functionality with secure session handling.</li>
<li>Responsive design for mobile and desktop.</li>
<li>Accessibility improvements (WCAG compliance).</li>
</ul>
<hr>
<h3><strong>3. Technical Requirements</strong></h3>
<p><strong>Backend:</strong></p>
<ul>
<li>Framework: Laravel</li>
<li>Database: MySQL</li>
<li>Authentication: Laravel Sanctum for session-based authentication</li>
</ul>
<p><strong>Frontend:</strong></p>
<ul>
<li>Framework: Vue.js (Composition API)</li>
<li>CSS: TailwindCSS</li>
<li>State Management: Vuex</li>
</ul>
<p><strong>Other Tools:</strong></p>
<ul>
<li>Notification Service: Twilio (for 2FA email integration)</li>
<li>Error Tracking: Sentry</li>
<li>Deployment: Docker, DigitalOcean</li>
</ul>
<hr>
<h3><strong>4. User Stories &amp; Tasks</strong></h3>
<h4><strong>Authentication</strong></h4>
<ol>
<li>
<p><strong>Login</strong></p>
<ul>
<li><em>As a user, I want to log in with my email and password securely.</em></li>
<li><strong>Tasks:</strong>
<ul>
<li>Create login form with validation.</li>
<li>Implement backend authentication using Laravel.</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>2FA Verification</strong></p>
<ul>
<li><em>As a user, I want to verify my login via a one-time email code.</em></li>
<li><strong>Tasks:</strong>
<ul>
<li>Generate and send OTP via email.</li>
<li>Create verification form.</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Forgot Password</strong></p>
<ul>
<li><em>As a user, I want to reset my password if I forget it.</em></li>
<li><strong>Tasks:</strong>
<ul>
<li>Create request reset form.</li>
<li>Implement token-based password reset logic.</li>
</ul>
</li>
</ul>
</li>
</ol>
<hr>
<h4><strong>Dashboard</strong></h4>
<ol start="4">
<li><strong>Customizable Widgets</strong>
<ul>
<li><em>As an admin, I want to add/remove widgets on my dashboard.</em></li>
<li><strong>Tasks:</strong>
<ul>
<li>Develop widget components (e.g., Donation Stats, Activity Log).</li>
<li>Implement drag-and-drop functionality.</li>
</ul>
</li>
</ul>
</li>
</ol>
<hr>
<h4><strong>Donor Management</strong></h4>
<ol start="5">
<li>
<p><strong>Donors Page</strong></p>
<ul>
<li><em>As an admin, I want to view, search, and filter a list of donors.</em></li>
<li><strong>Tasks:</strong>
<ul>
<li>Create donor list page with search and filter options.</li>
<li>Integrate backend API for fetching donor data.</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Donation List</strong></p>
<ul>
<li><em>As an admin, I want to view donations associated with a specific donor.</em></li>
<li><strong>Tasks:</strong>
<ul>
<li>Develop donation listing under a donor profile.</li>
<li>Add export-to-Excel feature.</li>
</ul>
</li>
</ul>
</li>
</ol>
<hr>
<h4><strong>Staff &amp; Roles Management</strong></h4>
<ol start="7">
<li><strong>Roles &amp; Permissions</strong>
<ul>
<li><em>As an admin, I want to define roles and assign permissions to staff members.</em></li>
<li><strong>Tasks:</strong>
<ul>
<li>Create role creation form.</li>
<li>Implement permission assignment with grouping.</li>
</ul>
</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>5. Acceptance Criteria</strong></h3>

Feature | Acceptance Criteria
-- | --
Login | User logs in successfully with correct credentials and is redirected to the dashboard.
2FA Verification | User receives a 2FA code via email, enters it, and successfully accesses the dashboard.
Donors Page | Donors list is displayed with working search and filters.
Roles & Permissions | Admin can create roles and assign grouped permissions.
Reports | Admin can generate and download donation reports in PDF/Excel formats.


<hr>
</body></html><!--EndFragment-->
</body>
</html>