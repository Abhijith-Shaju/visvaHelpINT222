# Answer Sheet

## 1. Student Login With JWT And MongoDB

Create an Express app with `Student` model fields like `name`, `email`, and `password`. During registration, hash the password using `bcrypt` and save the student in MongoDB. During login, compare the password and generate a JWT containing the student id.

Use middleware to read the `Authorization: Bearer <token>` header, verify the token using `jwt.verify()`, and attach the student id to `req.user`. The protected profile route should use this middleware before returning the logged-in student's data.

Core flow:

```js
app.post('/register', async (req, res) => {
  const student = await Student.create(req.body);
  res.json({ message: 'Student registered', student });
});

app.post('/login', async (req, res) => {
  const student = await Student.findOne({ email: req.body.email });
  const token = jwt.sign({ id: student._id }, 'secret');
  res.json({ token });
});

app.get('/profile', authMiddleware, async (req, res) => {
  const student = await Student.findById(req.user.id);
  res.json(student);
});
```

## 2. File Compression App With FS And Zlib

Use Express with a file upload middleware such as `multer`. After the text file is uploaded, create a readable stream from the uploaded file, pipe it through `zlib.createGzip()`, and write the compressed output to a `.gz` file.

The user can then download the compressed file using `res.download()`.

Core flow:

```js
app.post('/compress', upload.single('file'), (req, res) => {
  const input = fs.createReadStream(req.file.path);
  const outputPath = req.file.path + '.gz';
  const output = fs.createWriteStream(outputPath);

  input.pipe(zlib.createGzip()).pipe(output);

  output.on('finish', () => {
    res.download(outputPath);
  });
});
```

## 3. Employee Portal With RBAC

Create an employee schema with fields like `name`, `email`, `password`, and `role`. Roles can be `admin` or `employee`. After login, store the employee id and role inside the JWT.

Use authentication middleware to verify the token. Then use role-based middleware to allow only admins to access all employee records. Normal employees should only access their own profile.

Core flow:

```js
function allowRoles(...roles) {
  return (req, res, next) => {
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({ message: 'Access denied' });
    }
    next();
  };
}

app.get('/employees', auth, allowRoles('admin'), async (req, res) => {
  res.json(await Employee.find());
});

app.get('/employees/me', auth, async (req, res) => {
  res.json(await Employee.findById(req.user.id));
});
```

## 4. Notes API With Express And MongoDB

Create a `Note` model with fields like `title`, `content`, and `userId`. Use JWT authentication so only logged-in users can manage notes.

For create, attach `req.user.id` as the note owner. For update and delete, search using both note id and user id so users cannot modify another user's notes.

Core routes:

```js
app.post('/notes', auth, async (req, res) => {
  const note = await Note.create({ ...req.body, userId: req.user.id });
  res.status(201).json(note);
});

app.put('/notes/:id', auth, async (req, res) => {
  const note = await Note.findOneAndUpdate(
    { _id: req.params.id, userId: req.user.id },
    req.body,
    { new: true }
  );
  res.json(note);
});

app.delete('/notes/:id', auth, async (req, res) => {
  await Note.findOneAndDelete({ _id: req.params.id, userId: req.user.id });
  res.json({ message: 'Note deleted' });
});
```

## 5. Login System With Session And Cookies

Use `cookie-parser` and `express-session`. When the user logs in successfully, store the user id in `req.session.userId`. A middleware function can check if this value exists before allowing access to protected routes.

On logout, destroy the session and clear the cookie.

Core flow:

```js
app.use(cookieParser());
app.use(session({
  secret: 'session-secret',
  resave: false,
  saveUninitialized: false
}));

function isLoggedIn(req, res, next) {
  if (!req.session.userId) {
    return res.status(401).send('Please login first');
  }
  next();
}

app.post('/login', (req, res) => {
  req.session.userId = req.body.email;
  res.send('Logged in');
});

app.get('/dashboard', isLoggedIn, (req, res) => {
  res.send('Welcome to dashboard');
});

app.post('/logout', (req, res) => {
  req.session.destroy(() => {
    res.clearCookie('connect.sid');
    res.send('Logged out');
  });
});
```

## 6. Product Management With JWT And Middleware

Create a product schema with fields such as `name`, `price`, and `description`. Use JWT middleware to verify logged-in users. Add role middleware so only admins can add, update, or delete products. Normal users can only view products.

Core flow:

```js
app.get('/products', auth, async (req, res) => {
  res.json(await Product.find());
});

app.post('/products', auth, allowRoles('admin'), async (req, res) => {
  const product = await Product.create(req.body);
  res.status(201).json(product);
});
```

Important idea: authentication checks who the user is, while authorization checks what the user is allowed to do.

## 7. Log Saver Using FS Module

Create middleware that runs for every request. Inside the middleware, build a log line using the current date, request method, and request URL. Append that line to a text file using `fs.appendFile()`.

Core flow:

```js
app.use((req, res, next) => {
  const log = `${new Date().toISOString()} ${req.method} ${req.url}\n`;

  fs.appendFile('server.log', log, (err) => {
    if (err) console.error(err);
  });

  next();
});

app.get('/', (req, res) => {
  res.send('Home page visited');
});
```

This uses the `fs` module from Unit I and Express middleware from Unit III.
