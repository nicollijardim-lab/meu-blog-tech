# meu-blog-tech<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Espaço Empatia - Conexões Humanas</title>
    <style>
        /* Estilos Gerais */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f7fafc;
            color: #2d3748;
            line-height: 1.6;
        }

        /* Cabeçalho */
        header {
            background: linear-gradient(135deg, #4a90e2, #50e3c2);
            color: #ffffff;
            text-align: center;
            padding: 80px 20px;
        }

        header h1 {
            font-size: 3rem;
            margin-bottom: 10px;
        }

        header p {
            font-size: 1.2rem;
            opacity: 0.95;
        }

        /* Navegação */
        nav {
            background-color: #2b6cb0;
            display: flex;
            justify-content: center;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        nav a {
            color: white;
            padding: 15px 25px;
            text-decoration: none;
            font-weight: bold;
            transition: background 0.3s;
        }

        nav a:hover {
            background-color: #2c5282;
        }

        /* Layout Principal */
        .container {
            max-width: 1100px;
            margin: 30px auto;
            padding: 0 20px;
            display: flex;
            gap: 30px;
        }

        /* Conteúdo dos Posts */
        .main-content {
            flex: 3;
        }

        .post {
            background: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            margin-bottom: 30px;
        }

        .post-body {
            padding: 25px;
        }

        .post-title {
            color: #2b6cb0;
            font-size: 1.8rem;
            margin-bottom: 10px;
        }

        .post-meta {
            font-size: 0.85rem;
            color: #718096;
            margin-bottom: 15px;
        }

        .btn-link {
            display: inline-block;
            margin-top: 15px;
            padding: 10px 2
