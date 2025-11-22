Bug Report:

1. BUG001: AttributeError - Calling .strip() on None for Optional Bio Field
Bug Description: The "bio" field is optional (no "DataRequired()" validator in ProfileForm), so `form.bio.data` can be `None` when the field is left empty. Calling `.strip()` on `None` raises an `AttributeError: 'NoneType' object has no attribute 'strip'`, causing the application to crash. 
Location: app/routes.py - line 35 (register function); app/routes.py - line 85 (update function)

Code before fix: (Buggy) - Status Failed 
```python
# Line 35 in register() function
db.execute(
    'INSERT INTO users (username, full_name, email, age, bio) VALUES (?, ?, ?, ?, ?)',
    (form.username.data.strip(), form.full_name.data.strip(),
     form.email.data.strip(), form.age.data or None, form.bio.data.strip())  # BUG: .strip() on None
)

# Line 85 in update() function
db.execute(
    'UPDATE users SET username = ?, full_name = ?, email = ?, age = ?, bio = ? WHERE id = ?',
    (form.username.data.strip(), form.full_name.data.strip(),
     form.email.data.strip(), form.age.data or None, form.bio.data.strip(), user_id)  # BUG: .strip() on None
)
```

Code After: (Fixed) - Status Passed 
```python
# Line 35 in register() function
db.execute(
    'INSERT INTO users (username, full_name, email, age, bio) VALUES (?, ?, ?, ?, ?)',
    (form.username.data.strip(), form.full_name.data.strip(),
     form.email.data.strip(), form.age.data or None, 
     form.bio.data.strip() if form.bio.data else '')  # FIX: Handle None case
)

# Line 85 in update() function
db.execute(
    'UPDATE users SET username = ?, full_name = ?, email = ?, age = ?, bio = ? WHERE id = ?',
    (form.username.data.strip(), form.full_name.data.strip(),
     form.email.data.strip(), form.age.data or None, 
     form.bio.data.strip() if form.bio.data else '', user_id)  # FIX: Handle None case
)
```


2. BUG002: Resource Leak - Database Connection Not Closed on Successful Update
Bug Description: When a user update is successful, the code redirects to the profile page at line 90, but the database connection is never closed because "db.close()" at line 94 is never reached. This causes a resource leak where database connections remain open, which can lead to connection pool exhaustion over time, especially under load.  
Location: "app/routes.py" - line 90 in the "update()" function

Code before fix: (Buggy) - Status Failed 
```python
@bp.route('/update/<int:user_id>', methods=['GET', 'POST'])
def update(user_id):
    """Preload user data into the form for update and save changes."""
    db = get_db_connection(current_app.config['DATABASE'])
    user = db.execute('SELECT * FROM users WHERE id = ?', (user_id,)).fetchone()
    if not user:
        db.close()
        flash('User not found', 'error')
        return redirect(url_for('main.index'))

    form = ProfileForm()
    if request.method == 'GET':
        # ... form preloading code ...
    elif form.validate_on_submit():
        try:
            db.execute(
                'UPDATE users SET username = ?, full_name = ?, email = ?, age = ?, bio = ? WHERE id = ?',
                (form.username.data.strip(), form.full_name.data.strip(),
                 form.email.data.strip(), form.age.data or None, form.bio.data.strip(), user_id)
            )
            db.commit()
            flash('User updated successfully.', 'success')
            return redirect(url_for('main.profile', user_id=user_id))  # BUG: db.close() never reached
        except sqlite3.IntegrityError:
            flash('Error updating user: username or email conflict.', 'error')
    db.close()  # ❌ This line is never reached when update succeeds
    return render_template('update.html', form=form, user=user)
```

Code after: (Fixed) - Status Passed 
```python
@bp.route('/update/<int:user_id>', methods=['GET', 'POST'])
def update(user_id):
    """Preload user data into the form for update and save changes."""
    db = get_db_connection(current_app.config['DATABASE'])
    user = db.execute('SELECT * FROM users WHERE id = ?', (user_id,)).fetchone()
    if not user:
        db.close()
        flash('User not found', 'error')
        return redirect(url_for('main.index'))

    form = ProfileForm()
    if request.method == 'GET':
        # ... form preloading code ...
    elif form.validate_on_submit():
        try:
            db.execute(
                'UPDATE users SET username = ?, full_name = ?, email = ?, age = ?, bio = ? WHERE id = ?',
                (form.username.data.strip(), form.full_name.data.strip(),
                 form.email.data.strip(), form.age.data or None, 
                 form.bio.data.strip() if form.bio.data else '', user_id)
            )
            db.commit()
            flash('User updated successfully.', 'success')
            db.close()  # FIX: Close database connection before redirect
            return redirect(url_for('main.profile', user_id=user_id))
        except sqlite3.IntegrityError:
            flash('Error updating user: username or email conflict.', 'error')
    db.close()
    return render_template('update.html', form=form, user=user)
```

3. BUG003: None Value Not Normalized When Preloading Form Data
Bug Description: When preloading form data from the database, if `user['bio']` is `None` (stored as NULL in database), it's directly assigned to `form.bio.data`. While this won't crash immediately, it can cause issues: Templates may not handle None values properly, when the form is submitted with a None bio value, it will trigger Bug001 (AttributeError) and inconsistent data handling between registration and update flows
Location: "app/routes.py" - line 79 in the "update()" function

Code before fix: (Buggy) - Status Failed 
```python
if request.method == 'GET':
    # Preload current values into the form so user can edit them
    form.username.data = user['username']
    form.full_name.data = user['full_name']
    form.email.data = user['email']
    form.age.data = user['age']
    form.bio.data = user['bio']  # BUG: Can be None, should normalize to empty string
```

### After Code (Fixed) - Status Passed 
```python
if request.method == 'GET':
    # Preload current values into the form so user can edit them
    # Normalize None values to empty strings for optional fields
    form.username.data = user['username']
    form.full_name.data = user['full_name']
    form.email.data = user['email']
    form.age.data = user['age']
    form.bio.data = user['bio'] if user['bio'] is not None else ''  # FIX: Normalize None to empty string
```

Debugging Process and Lessons Learned

1. Debugging Process
During testing, I found a few errors in the app and fixed them. The first problem happened when the bio field was left empty, which caused the app to crash. I solved this by making sure empty values are handled safely. I also noticed the database connection wasn’t closing properly, which caused it to lock. I fixed this by ensuring the app closes the connection after each use. After these changes, the app worked smoothly with no more errors.

2. Lessons Learned

Don't assume optional form fields will have values. Resource Management is important and you should always close resources (database connections, files, etc.) in all code paths. Comprehensive Testing is a must and should include testing empty fields

