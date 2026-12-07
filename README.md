# Remix of RedPay Account Manager

I want to create a app Called REDPAY <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Create Account</title>

<style>
:root{
  --bg-start:#120407;
  --bg-end:#000000;
  --card:#1a1a1a;
  --input:#222;
  --text:#ffffff;
  --muted:#9b9b9b;
  --accent:#ff2d2d;
  --radius:18px;
}

*{
  box-sizing:border-box;
  font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
}

body{
  margin:0;
  min-height:100vh;
  background: radial-gradient(circle at top, #290000, var(--bg-end));
  display:flex;
  justify-content:center;
  align-items:center;
  padding:20px;
  color:var(--text);
}

.card{
  width:100%;
  max-width:420px;
  background:rgba(0,0,0,0.45);
  backdrop-filter: blur(14px);
  border-radius:24px;
  padding:24px;
}

label{
  font-size:14px;
  margin-bottom:6px;
  display:block;
  color:#eaeaea;
}

.row{
  display:flex;
  gap:12px;
}

.field{
  margin-bottom:18px;
  flex:1;
}

input, select{
  width:100%;
  padding:14px 16px;
  border-radius:var(--radius);
  border:none;
  outline:none;
  background:var(--input);
  color:var(--text);
  font-size:15px;
}

input::placeholder{
  color:var(--muted);
}

select{
  appearance:none;
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='20' height='20' fill='white'%3E%3Cpath d='M5 7l5 5 5-5'/%3E%3C/svg%3E");
  background-repeat:no-repeat;
  background-position:right 16px center;
}

button{
  width:100%;
  padding:16px;
  border-radius:20px;
  border:none;
  background:var(--accent);
  color:white;
  font-size:16px;
  font-weight:600;
  cursor:pointer;
  margin-top:10px;
}

button:active{
  transform:scale(0.98);
}
</style>
</head>

<body>

<div class="card">

  <div class="row">
    <div class="field">
      <label>First Name</label>
      <input type="text" placeholder="John">
    </div>

    <div class="field">
      <label>Last Name</label>
      <input type="text" placeholder="Doe">
    </div>
  </div>

  <div class="field">
    <label>Phone Number</label>
    <input type="tel" placeholder="+234 800 000 0000">
  </div>

  <div class="field">
    <label>Email</label>
    <input type="email" placeholder="john@example.com">
  </div>

  <div class="field">
    <label>Password</label>
    <input type="password" placeholder="••••••••">
  </div>

  <div class="field">
    <label>Country</label>
    <select>
      <option>Nigeria</option>
      <option>Ghana</option>
      <option>Kenya</option>
      <option>South Africa</option>
    </select>
  </div>

  <button>Create Account</button>

</div>

</body>
</html>

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/472afd96-f8e9-430a-aeee-763a09786fc2).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
