<html>
<body>
<!--StartFragment--><html><head></head><body><p>For your <strong>University Rating</strong> feature, you should implement the following <strong>5 UI screens</strong>:</p>
<hr>
<h3><strong>1️⃣ University List Page (Home)</strong></h3>
<p><strong>📌 Purpose:</strong> Displays all universities with a summary of their ratings.<br>
<strong>🖥️ UI Components:</strong><br>
✅ University cards with name, category, and average rating<br>
✅ Clickable cards that navigate to the <strong>University Detail Page</strong><br>
✅ Search/filter options (optional)</p>
<p>➡ <strong>Example:</strong></p>
<ul>
<li><code inline="">/universities</code> → List of universities</li>
</ul>
<hr>
<h3><strong>2️⃣ University Detail Page</strong></h3>
<p><strong>📌 Purpose:</strong> Shows detailed ratings and reviews for a specific university.<br>
<strong>🖥️ UI Components:</strong><br>
✅ University name, category, and average rating<br>
✅ List of student reviews<br>
✅ Review submission form</p>
<p>➡ <strong>Example:</strong></p>
<ul>
<li><code inline="">/universities/{id}</code> → Detailed view of the university</li>
</ul>
<hr>
<h3><strong>3️⃣ Compare Universities Page</strong></h3>
<p><strong>📌 Purpose:</strong> Allows users to compare multiple universities side by side.<br>
<strong>🖥️ UI Components:</strong><br>
✅ Comparison table with ratings, tuition fees, job opportunities<br>
✅ "View Reviews" button for detailed student feedback</p>
<p>➡ <strong>Example:</strong></p>
<ul>
<li><code inline="">/universities/compare</code> → Compare universities</li>
</ul>
<hr>
<h3><strong>4️⃣ Submit Review Page (Optional if not inside detail page)</strong></h3>
<p><strong>📌 Purpose:</strong> A dedicated page where students can submit their reviews.<br>
<strong>🖥️ UI Components:</strong><br>
✅ Review input form<br>
✅ Star rating selection<br>
✅ Submit button</p>
<p>➡ <strong>Example:</strong></p>
<ul>
<li><code inline="">/universities/{id}/review</code> → Submit a new review</li>
</ul>
<hr>
<h3><strong>5️⃣ Review Modal / Popup (For Quick View Reviews)</strong></h3>
<p><strong>📌 Purpose:</strong> A modal to show student reviews when clicking "View Reviews" in <strong>comparison or detail pages</strong>.<br>
<strong>🖥️ UI Components:</strong><br>
✅ List of reviews with stars and comments<br>
✅ Close button</p>
<p>➡ <strong>Example:</strong></p>
<ul>
<li>Triggered inside <code inline="">/universities/compare</code> or <code inline="">/universities/{id}</code></li>
</ul>
<hr>
<h3><strong>🔹 Summary of Required UIs</strong></h3>

# | Page Name | URL Example
-- | -- | --
1️⃣ | University List Page | /universities
2️⃣ | University Detail Page | /universities/{id}
3️⃣ | Compare Universities Page | /universities/compare
4️⃣ | Submit Review Page (Optional) | /universities/{id}/review
5️⃣ | Review Modal (Popup) | Inside Compare or Detail Page


<p>Would you like <strong>any modifications or additional features?</strong> 🚀</p></body></html><!--EndFragment-->
</body>
</html>