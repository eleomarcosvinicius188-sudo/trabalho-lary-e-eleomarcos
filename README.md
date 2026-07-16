# trabalho-lary-e-eleomarcos
<!DOCTYPE html>
<html lang="pt-BR">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Impulso digital Studio</title>
    <link rel="stylesheet" href="marcoslary.css">
</head>

<body>

    <header>

        <nav>

            <h2 class="logo">Impulso digital Studio</h2>

            <ul>

                <li><a href="#inicio">Início</a></li>
                <li><a href="#servicos">Serviços</a></li>
                <li><a href="#sobre">Sobre</a></li>
                <li><a href="#contato">Contato</a></li>

            </ul>

        </nav>

        <section class="hero" id="inicio">

            <div class="texto">

                <h1>Transformamos ideias em marcas que conquistam o digital.</h1>

                <p>
                    Somos uma agência especializada em Marketing Digital,
                    Branding, Design e Tráfego Pago.
                    Levamos sua empresa para outro nível.
                </p>

                <a href="#" class="btn">Solicitar Orçamento</a>

            </div>

            <div class="imagem">

                <img src="https://images.unsplash.com/photo-1552664730-d307ca884978?w=900" alt="Marketing">

            </div>

        </section>

    </header>

    <section class="servicos" id="servicos">

        <h2>Nossos Serviços</h2>

        <div class="cards">

            <div class="card">

                <img src="https://images.unsplash.com/photo-1611162616475-46b635cb6868?w=600" alt="Social Media">

                <h3> Social Media</h3>

                <p>
                    Gerenciamento de redes sociais, criação de conteúdo e
                    estratégias para aumentar seu engajamento.
                </p>

            </div>

            <div class="card">

                <img src="https://images.unsplash.com/photo-1545239351-1141bd82e8a6?w=600" alt="Design">

                <h3> Design Gráfico</h3>

                <p>
                    Criação de logotipos, identidade visual, banners,
                    posts e materiais personalizados.
                </p>

            </div>

            <div class="card">

                <img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=600" alt="Tráfego Pago">

                <h3> Tráfego Pago</h3>

                <p>
                    Campanhas inteligentes para gerar clientes,
                    aumentar vendas e fortalecer sua marca.
                </p>

            </div>

        </div>

    </section>

    <section class="sobre" id="sobre">

        <div class="conteudo">

            <div class="foto">

                <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?w=900" alt="Equipe">

            </div>

            <div class="textoSobre">

                <h2>Sobre a impulso digital</h2>

                <p>
                    A impulso digital Studio nasceu da união da criatividade de
                    <strong>Eleomarcos</strong> e <strong>Laryssa</strong>.
                    Nossa missão é criar estratégias digitais capazes de
                    transformar empresas em marcas reconhecidas.
                </p>

                <p>
                    Trabalhamos com inovação, criatividade e tecnologia para
                    entregar resultados reais aos nossos clientes.
                </p>

            </div>

        </div>

    </section>

    <section class="numeros">

        <div class="item">
            <h2>+150</h2>
            <p>Projetos</p>
        </div>

        <div class="item">
            <h2>+90</h2>
            <p>Clientes</p>
        </div>

        <div class="item">
            <h2>98%</h2>
            <p>Satisfação</p>
        </div>

        <div class="item">
            <h2>24h</h2>
            <p>Suporte</p>
        </div>

    </section>

    <section class="contato" id="contato">

        <h2>Vamos criar algo incrível?</h2>

        <p>Entre em contato e faça seu orçamento.</p>

        <a href="#" class="btn">Falar Conosco</a>

    </section>

    <footer>

        <h2>Impulso digital Studio</h2>

        <p>Criatividade • Estratégia • Resultados</p>

        <p>© 2026 Todos os direitos reservados.</p>

    </footer>

</body>

</html>


*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI',sans-serif;
    scroll-behavior:smooth;
}

body{
    background:#08111f;
    color:#fff;
}

header{
    min-height:100vh;
    background:linear-gradient(135deg,#08111f,#8912a058,#1e63ff);
}

nav{
    width:90%;
    margin:auto;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:25px 0;
}

.logo{
    color:#00d4ff;
    font-size:35px;
}

nav ul{
    display:flex;
    list-style:none;
    gap:30px;
}

nav a{
    color:white;
    text-decoration:none;
    transition:.3s;
}

nav a:hover{
    color:#00d4ff;
}

.hero{
    width:90%;
    margin:auto;
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap:60px;
    padding:70px 0;
    flex-wrap:wrap;
}

.texto{
    flex:1;
}

.texto h1{
    font-size:55px;
    margin-bottom:20px;
}

.texto p{
    font-size:20px;
    color:#d8d8d8;
    margin-bottom:40px;
    line-height:35px;
}

.btn{
    display:inline-block;
    background:#00d4ff;
    color:#08111f;
    text-decoration:none;
    padding:15px 35px;
    border-radius:50px;
    font-weight:bold;
    transition:.4s;
}

.btn:hover{
    background:white;
    transform:translateY(-5px);
}

.imagem img{
    width:520px;
    max-width:100%;
    border-radius:25px;
    box-shadow:0 20px 50px rgba(0,0,0,.4);
}

.servicos{
    padding:100px 10%;
    text-align:center;
    background:#101b33;
}

.servicos h2{
    font-size:45px;
    margin-bottom:60px;
}

.cards{
    display:flex;
    gap:35px;
    justify-content:center;
    flex-wrap:wrap;
}

.card{
    width:330px;
    background:#162544;
    border-radius:20px;
    overflow:hidden;
    transition:.4s;
}

.card:hover{
    transform:translateY(-10px);
    box-shadow:0 20px 40px rgba(0,212,255,.3);
}

.card img{
    width:100%;
    height:220px;
    object-fit:cover;
}

.card h3{
    margin:20px;
    color:#00d4ff;
}

.card p{
    padding:0 20px 30px;
    color:#ddd;
    line-height:28px;
}

.sobre{
    padding:100px 10%;
}

.conteudo{
    display:flex;
    align-items:center;
    gap:60px;
    flex-wrap:wrap;
}

.foto img{
    width:500px;
    max-width:100%;
    border-radius:20px;
}

.textoSobre{
    flex:1;
}

.textoSobre h2{
    font-size:45px;
    margin-bottom:25px;
}

.textoSobre p{
    line-height:35px;
    color:#ccc;
    margin-bottom:20px;
}

.numeros{
    display:flex;
    justify-content:center;
    gap:60px;
    flex-wrap:wrap;
    background:#162544;
    padding:70px;
}

.item{
    text-align:center;
}

.item h2{
    color:#00d4ff;
    font-size:50px;
}

.item p{
    margin-top:10px;
    color:#ddd;
}

.contato{
    text-align:center;
    padding:100px 20px;
}

.contato h2{
    font-size:45px;
    margin-bottom:20px;
}

.contato p{
    margin-bottom:40px;
    color:#ccc;
    font-size:20px;
}

footer{
    background:#050b16;
    padding:35px;
    text-align:center;
}

footer h2{
    color:#00d4ff;
    margin-bottom:10px;
}

footer p{
    color:#999;
    margin:5px;
}

@media(max-width:900px){

.hero{
    flex-direction:column;
    text-align:center;
}

nav{
    flex-direction:column;
    gap:20px;
}

nav ul{
    flex-wrap:wrap;
    justify-content:center;
}

.texto h1{
    font-size:40px;
}

.conteudo{
    flex-direction:column;
    text-align:center;
}

}
