Welcome to the sumit wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Random Website</title>
    <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.1.2/dist/tailwind.min.css" rel="stylesheet">
</head>
<body class="bg-gray-100">
    <header class="text-center p-5 bg-blue-500 text-white">
        <h1>Random Website</h1>
    </header>
    <nav class="flex justify-center p-3 bg-gray-200">
        <a href="#" class="mx-2 text-blue-500 hover:text-blue-700">Home</a>
        <a href="#" class="mx-2 text-blue-500 hover:text-blue-700">About</a>
        <a href="#" class="mx-2 text-blue-500 hover:text-blue-700">Contact</a>
    </nav>
    <main class="p-5">
        <button id="changeContent" class="p-2 bg-blue-500 text-white rounded hover:bg-blue-700">Change Content</button>
        <div id="content" class="mt-5">
            <!-- Random content will be displayed here -->
        </div>
    </main>
    <footer class="text-center p-3 bg-gray-200">
        © 2024 Random Website
    </footer>

    <script src="script.js"></script>
</body>
</html>
