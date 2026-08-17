<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Uma Aventura</title>

    <link rel="stylesheet" href="style.css">

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Bai+Jamjuree:wght@400;600;700&display=swap" rel="stylesheet">
</head>

<body>

    <main>
        <div>
            <h1>Encontrando uma cidade perdida</h1>

            <p>
                Você está prestes a começar uma grande aventura.
                Escolha seu destino para iniciar a jornada!
            </p>

            <button>Rio de Janeiro</button>
            <button>Amazonas</button>
        </div>
    </main>

    <script src="script.js"></script>
</body>
</html>
body {
    background-color: #1D4221;
    color: white;
    font-family: "Bai Jamjuree", sans-serif;

    display: flex;
    justify-content: center;
    align-items: center;

    height: 700px;
    margin: 0;
}

main {
    text-align: center;
    max-width: 700px;
}

h1 {
    font-size: 40px;
}

p {
    font-size: 20px;
}

button {
    background-color: #64A712;
    color: white;
    font-family: "Bai Jamjuree", sans-serif;

    border: none;
    padding: 15px 25px;
    margin: 10px;

    font-size: 18px;
    cursor: pointer;
    border-radius: 8px;
}

button:hover {
    background-color: #7FCB20;
}
const botoes = document.querySelectorAll("button");

botoes[0].addEventListener("click", function() {
    alert("Você começa sua jornada no Rio de Janeiro!");
});

botoes[1].addEventListener("click", function() {
    alert("Você escolheu o Amazonas!");
});
const botoes = document.querySelectorAll("button");
