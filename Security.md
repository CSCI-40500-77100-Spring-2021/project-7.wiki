# Security of Stonks Authentication 

## Hashing passwords using Node.js and bcrypt library
- Bcrypt library allows us to hash and compare passwords. It is a way to hash and store passwords safely in the database. 
- We implemented the authentication using bcrypt so that it can store the passwords in PostgreSQL database. 
- The following is an example from our database of how we safe the information for log in and registration in our database:
```
[
  {
    id: '5',
    name: 'Anna',
    email: 'anna@gmail.com',
    password: '$2b$10$Y7X1WbJ75HWC6tBkx6Jdq.Z6MoI9jb2hQHzCzH3c83yH9rieJN7Lm'
  }
]
```
## Code Below
```js
app.post("/users/register", async (req, res) =>{
  let { name, email, password, password2}= req.body;
  
  console.log({
    name,
    email,
    password,
    password2
  });

  let errors = [];
// validate fields are filled in
  if(!name || !email || !password || !password2){
    errors.push({ message: "Please enter all fields" })
  }
// validate min pass length
  if(password.length < 6){
    errors.push({ message: "Password should be at least 6 characters" });
  }
// make sure passwords are the same
  if(password != password2){
    errors.push({ message: "Passwords do not match" });
  }
  if(errors.length > 0){
    res.render("register", { errors });
  }else{
    //for validation has passed
// use bcrypt to hash password
    let hashedPassword = await bcrypt.hash(password, 10);
    console.log(hashedPassword);

    pool.query(
// check if email is already registered
      `SELECT * FROM users
      WHERE email = $1`, [email], (err, results)=>{
        if(err){
          throw err;
        }

        console.log(results.rows);
// if results row are not empty then this email has been registered
        if(results.rows.length > 0){
          errors.push({message: "Email already registered"});
          res.render("register", {errors});
        }else{
// insert new user record wit hashed password
          pool.query(
            `INSERT INTO users (name, email, password)
            VALUES ($1, $2, $3)
            RETURNING id, password`, [name, email, hashedPassword], 
            (err, results)=> {
              if (err){
                throw err;
              }
              console.log(results.rows);
              req.flash("success_msg", "You are now registered. Please log in");
              res.redirect("/users/login");
            }
          );
          
        }
      }
    );
  }
});
```