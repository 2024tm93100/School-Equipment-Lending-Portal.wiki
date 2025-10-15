Welcome to the School-Equipment-Lending-Portal wiki!

<html>
<body>
<!--StartFragment--><html><head></head><body><p>Perfect 👍<br>
Here’s your <strong>revised and improved version</strong> of the design document — now updated with:<br>
✅ the <strong>quantity-aware overlap enhancement</strong>,<br>
✅ the <strong><code inline="">requested_quantity</code></strong> addition,<br>
✅ <strong>optional enhancements</strong> (dynamic availability, EquipmentAvailability view, overdue tracking), and<br>
✅ clarification of <strong>Admin/Staff flow improvements</strong>.</p>
<hr>
<h1>🏫 School-Equipment-Lending-Portal</h1>
<p>A web-based platform to efficiently manage and track the borrowing, approval, issuing, and return of shared school assets (e.g., sports kits, lab equipment, musical instruments) for students and staff.</p>
<hr>
<h2>🎯 Project Focus (Task 1 – Oct 16–17)</h2>
<blockquote>
<p>✅ <strong>Read assignment → summarize all use cases</strong><br>
✅ <strong>Finalize architecture diagram, tech stack, and database schema (ERD + relationships)</strong></p>
</blockquote>
<hr>
<h2>🧩 Step 1 — Summary of the Assignment</h2>
<h3><strong>Objective</strong></h3>
<p>Build a <strong>School Equipment Lending Portal</strong> for managing equipment requests, approvals, and returns for students and staff.<br>
It should handle multi-quantity items, avoid schedule conflicts intelligently, and enable administrators to monitor equipment usage and availability.</p>
<hr>
<h3><strong>User Roles</strong></h3>
<h4>🧑‍🎓 Student</h4>
<ul>
<li>
<p>View available equipment</p>
</li>
<li>
<p>Request equipment with <strong>quantity</strong>, start date, and end date</p>
</li>
<li>
<p>View request status and history</p>
</li>
<li>
<p>Return borrowed items</p>
</li>
</ul>
<h4>🧑‍🏫 Staff</h4>
<ul>
<li>
<p>Approve or reject student borrow requests</p>
</li>
<li>
<p>Manage borrowing schedule intelligently — avoid overlaps <strong>based on available quantity</strong></p>
</li>
<li>
<p>Mark equipment as returned</p>
</li>
</ul>
<h4>🧑‍💼 Admin</h4>
<ul>
<li>
<p>Manage equipment inventory (CRUD)</p>
</li>
<li>
<p>Monitor overall usage, availability, and overdue items</p>
</li>
<li>
<p>Manage user roles (Student/Staff/Admin)</p>
</li>
<li>
<p>View analytics on borrowing patterns</p>
</li>
</ul>
<hr>
<h2>⚙️ Core Use Cases</h2>

Use Case | Actor | Description
-- | -- | --
UC1 – User Registration & Login | All users | Sign up/login (JWT auth), roles: Student/Staff/Admin
UC2 – View Equipment List | All | View available items with category & quantity filters
UC3 – Request Equipment | Student | Submit a borrow request with quantity, start, end dates
UC4 – Approve/Reject Request (with quantity-aware overlap check) | Staff/Admin | Approve only if total overlapping borrowed quantity ≤ available stock
UC5 – Issue/Return Equipment | Staff/Admin | Mark as issued or returned; restore availability
UC6 – Manage Equipment Inventory | Admin | CRUD operations on equipment details
UC7 – Overdue/Availability Tracking | System | Identify overdue or low-availability items
UC8 – Notifications (optional) | System | Notify users via RabbitMQ/Kafka for approval/overdue events
UC9 – Analytics (optional) | Admin | Generate reports on equipment usage & trends


<hr>
<h2>🚀 Optional Enhancements (Recommended)</h2>
<h3>1. <strong>Dynamic Equipment Availability</strong></h3>
<ul>
<li>
<p>Automatically compute <code inline="">available_quantity</code> using triggers or service-layer logic.</p>
<pre><code class="language-sql">available_quantity = total_quantity - SUM(requested_quantity WHERE status IN ('APPROVED','ISSUED'))
</code></pre>
</li>
<li>
<p>Prevent race conditions by locking during approval transactions.</p>
</li>
</ul>
<h3>2. <strong>EquipmentAvailability View</strong></h3>
<p>Create a SQL View to show per-equipment current availability:</p>
<pre><code class="language-sql">CREATE VIEW EquipmentAvailability AS
SELECT 
  e.equipment_id,
  e.name,
  e.total_quantity,
  e.total_quantity - COALESCE(SUM(br.requested_quantity),0) AS available_quantity
FROM Equipment e
LEFT JOIN BorrowRequest br 
  ON e.equipment_id = br.equipment_id 
  AND br.status IN ('APPROVED', 'ISSUED')
GROUP BY e.equipment_id, e.name, e.total_quantity;
</code></pre>
<h3>3. <strong>Overdue Detection</strong></h3>
<ul>
<li>
<p>Daily cron job or scheduled task:</p>
<pre><code class="language-sql">SELECT request_id, user_id, equipment_id
FROM BorrowRequest
WHERE status='APPROVED' AND end_date &lt; CURRENT_DATE;
</code></pre>
</li>
<li>
<p>Send <strong>RabbitMQ/Kafka event</strong> → triggers user notification.</p>
</li>
</ul>
<h3>4. <strong>Partial Return Support</strong></h3>
<ul>
<li>
<p>Add <code inline="">returned_quantity</code> field in <code inline="">BorrowRequest</code>.</p>
</li>
<li>
<p>If partially returned, adjust <code inline="">available_quantity</code> dynamically.</p>
</li>
</ul>
<hr>
<h2>✅ Next Step</h2>
<p>Would you like me to now generate:</p>
<ul>
<li>
<p>A <strong>UML ERD diagram (visual)</strong> and</p>
</li>
<li>
<p>A <strong>UML Sequence Diagram</strong> for the <em>quantity-aware approval flow</em></p>
</li>
</ul>
<p>so that you can include them in your assignment documentation?</p></body></html><!--EndFragment-->
</body>
</html>