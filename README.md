<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="My first beginner-friendly HTML page.">
    <title>My First Website</title>
</head>
<body>

    <!-- Page Header -->
    <header>
        <h1>Welcome to My First Website</h1>
    </header>

    <!-- Navigation Menu -->
    <nav>
        <a href="#about">About</a> |
        <a href="#services">Services</a> |
        <a href="#contact">Contact</a>
    </nav>

    <!-- Main Content -->
    <main>
        <section id="about">
            <h2>About Me</h2>
            <p>Hello! I am learning HTML. This is my very first web page.</p>
        </section>

        <section id="services">
            <h2>My Services</h2>
            <ul>
                <li>Web Design</li>
                <li>Web Development</li>
            </ul>
        </section>

        <section id="contact">
            <h2>Contact Me</h2>
            <form>
                <input type="text" placeholder="Your Name" required>
                <input type="email" placeholder="Your Email" required>
                <button type="submit">Send</button>
            </form>
        </section>
    </main>

    <!-- Page Footer -->
    <footer>
        <p>&copy; 2025 My First Website</p>
    </footer>

</body>
</html>
