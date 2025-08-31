<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mapa da Loja Pronta - Fontes de Moda Feminina Lucrativa</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: #f8f9fa;
        }

        .container {
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
            background-color: white;
            box-shadow: 0 0 20px rgba(0,0,0,0.1);
        }

        .header {
            text-align: center;
            padding: 40px 0;
            background: linear-gradient(135deg, #ff6b6b, #ff8e8e);
            color: white;
            margin: -20px -20px 40px -20px;
        }

        .headline {
            font-size: 2.5em;
            font-weight: bold;
            margin-bottom: 20px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .subheadline {
            font-size: 1.3em;
            margin-bottom: 30px;
            opacity: 0.95;
        }

        .section {
            margin-bottom: 40px;
            padding: 30px;
            border-radius: 10px;
        }

        .problem-section {
            background-color: #fff3cd;
            border-left: 5px solid #ffc107;
        }

        .solution-section {
            background-color: #d1ecf1;
            border-left: 5px solid #17a2b8;
        }

        .benefits-section {
            background-color: #d4edda;
            border-left: 5px solid #28a745;
        }

        .price-section {
            background-color: #f8d7da;
            border-left: 5px solid #dc3545;
            text-align: center;
        }

        .cta-section {
            background: linear-gradient(135deg, #28a745, #20c997);
            color: white;
            text-align: center;
            padding: 40px;
            border-radius: 15px;
        }

        .section-title {
            font-size: 1.8em;
            margin-bottom: 20px;
            color: #333;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .emoji {
            font-size: 1.2em;
        }

        .problem-list, .benefits-list {
            list-style: none;
            padding-left: 0;
        }

        .problem-list li, .benefits-list li {
            margin-bottom: 15px;
            padding-left: 30px;
            position: relative;
        }

        .problem-list li:before {
            content: "❌";
            position: absolute;
            left: 0;
        }

        .benefits-list li:before {
            content: "✅";
            position: absolute;
            left: 0;
        }

        .price-original {
            font-size: 1.2em;
            text-decoration: line-through;
            color: #666;
            margin-bottom: 10px;
        }

        .price-current {
            font-size: 2.5em;
            font-weight: bold;
            color: #dc3545;
            margin-bottom: 20px;
        }

        .cta-button {
            display: inline-block;
            background: linear-gradient(135deg, #ffc107, #ffcd39);
            color: #333;
            padding: 20px 40px;
            font-size: 1.3em;
            font-weight: bold;
            text-decoration: none;
            border-radius: 50px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
            transition: all 0.3s ease;
            margin: 20px 0;
            text-transform: uppercase;
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(0,0,0,0.3);
        }

        .guarantee {
            background-color: #e2f3ff;
            padding: 20px;
            border-radius: 10px;
            margin: 30px 0;
            text-align: center;
            border: 2px dashed #007bff;
        }

        .testimonial {
            background-color: #f8f9fa;
            padding: 25px;
            border-radius: 10px;
            margin: 20px 0;
            border-left: 4px solid #007bff;
            font-style: italic;
        }

        .urgency {
            background-color: #ff6b6b;
            color: white;
            padding: 15px;
            text-align: center;
            margin: 20px 0;
            border-radius: 5px;
            font-weight: bold;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { opacity: 1; }
            50% { opacity: 0.7; }
            100% { opacity: 1; }
        }

        .bonus-box {
            background: linear-gradient(135deg, #6f42c1, #8a63d2);
            color: white;
            padding: 25px;
            border-radius: 10px;
            margin: 20px 0;
        }

        .social-proof {
            text-align: center;
            margin: 30px 0;
        }

        .social-proof img {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            margin: 0 10px;
        }

        @media (max-width: 768px) {
            .container {
                margin: 0;
                padding: 15px;
            }
            
            .headline {
                font-size: 2em;
            }
            
            .section {
                padding: 20px;
            }
            
            .cta-button {
                padding: 15px 30px;
                font-size: 1.1em;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Header -->
        <div class="header">
            <h1 class="headline">🛍️ Mapa da Loja Pronta</h1>
            <p class="subheadline">Monte sua loja de moda feminina em tempo recorde com fornecedores confiáveis de modinha, moda modesta, boutique, alfaiataria e camisaria — tudo em um só guia prático e testado.</p>
        </div>

        <!-- Problema -->
        <div class="section problem-section">
            <h2 class="section-title"><span class="emoji">🚨</span> Você sonha em ter sua loja de moda feminina, mas se sente travada?</h2>
            <ul class="problem-list">
                <li>Não sabe onde encontrar fornecedores confiáveis</li>
                <li>Tem medo de cair em golpes ou perder dinheiro</li>
                <li>Já perdeu horas pesquisando contatos na internet sem saber se são bons</li>
                <li>Não faz ideia de quais segmentos investir primeiro</li>
            </ul>
        </div>

        <!-- Solução -->
        <div class="section solution-section">
            <h2 class="section-title"><span class="emoji">💡</span> A Solução que Você Estava Procurando</h2>
            <p><strong>Foi pensando nisso que criei o Mapa da Loja Pronta.</strong></p>
            <p>Um guia simples e direto que reúne, em um só lugar, os fornecedores que você precisa para começar sua loja do zero — sem perder tempo e sem correr riscos.</p>
            
            <div style="margin: 20px 0;">
                <p><strong>Com ele, você terá acesso imediato a fornecedores confiáveis de:</strong></p>
                <ul class="benefits-list">
                    <li>Modinha</li>
                    <li>Moda Modesta</li>
                    <li>Moda Boutique</li>
                    <li>Alfaiataria</li>
                    <li>Camisaria</li>
                </ul>
            </div>
        </div>

        <!-- O que você recebe -->
        <div class="section benefits-section">
            <h2 class="section-title"><span class="emoji">🎁</span> O que Você Recebe no Mapa da Loja Pronta</h2>
            <ul class="benefits-list">
                <li><strong>📌 Lista organizada</strong> de fontes de moda feminina lucrativa (WhatsApp, Instagram, sites)</li>
                <li><strong>✅ Checklist Express:</strong> "Como fazer seu primeiro pedido sem erro"</li>
                <li><strong>🚀 Mini-guia Bônus:</strong> "3 passos para escolher o fornecedor certo para o seu estilo de loja"</li>
                <li><strong>🎥 Vídeo rápido</strong> explicando como identificar e negociar com fornecedores de forma segura</li>
            </ul>
        </div>

        <!-- Diferencial -->
        <div class="section">
            <h2 class="section-title"><span class="emoji">💎</span> O Diferencial</h2>
            <p><strong>Não é apenas uma lista copiada da internet.</strong></p>
            <p>São contatos validados e testados, fruto de mais de <strong>6 anos de experiência real</strong> no mercado de moda feminina.</p>
            <p>Você terá em mãos exatamente o que outras iniciantes passam meses ou até anos tentando descobrir sozinhas.</p>
        </div>

        <!-- Bônus Especial -->
        <div class="bonus-box">
            <h3 style="margin-bottom: 15px;">🎁 BÔNUS ESPECIAL</h3>
            <p>Além de tudo isso, você ainda ganha acesso ao nosso grupo VIP no WhatsApp com outras empreendedoras que estão começando suas lojas. Troque experiências, tire dúvidas e cresça junto com quem entende seus desafios!</p>
        </div>

        <!-- Resultados -->
        <div class="section">
            <h2 class="section-title"><span class="emoji">🚀</span> Os Resultados que Você Vai Alcançar</h2>
            <p>Com as fontes de moda feminina lucrativa você consegue:</p>
            <ul class="benefits-list">
                <li>Economizar tempo e começar sua loja em dias, não em meses</li>
                <li>Evitar erros e compras em fornecedores ruins</li>
                <li>Ter segurança para dar os primeiros passos</li>
                <li>Montar uma loja já com peças certas para o seu público</li>
            </ul>
        </div>

        <!-- Urgência -->
        <div class="urgency">
            ⏰ ATENÇÃO: Esta oferta especial é por tempo limitado!
        </div>

        <!-- Preço -->
        <div class="section price-section">
            <h2 class="section-title"><span class="emoji">💰</span> Investimento Irresistível</h2>
            <p>Você terá acesso a tudo isso por um valor acessível, menor do que você gastaria em apenas uma peça de roupa para revenda.</p>
            <div class="price-original">De R$ 97,90</div>
            <div class="price-current">Por apenas R$ 47,99</div>
            <p style="color: #28a745; font-weight: bold;">🔥 Desconto de mais de 50%!</p>
        </div>

        <!-- Garantia -->
        <div class="guarantee">
            <h3>🛡️ GARANTIA DE 7 DIAS</h3>
            <p>Se por qualquer motivo você não ficar satisfeita com o conteúdo, devolvemos 100% do seu dinheiro. Sem perguntas, sem complicações.</p>
        </div>

        <!-- Depoimento -->
        <div class="testimonial">
            <p>"Eu estava há meses tentando encontrar fornecedores confiáveis e não conseguia. Com o Mapa da Loja Pronta, em 3 dias já tinha feito meu primeiro pedido e hoje minha loja está funcionando perfeitamente!"</p>
            <p style="text-align: right; margin-top: 15px;"><strong>- Maria Silva, São Paulo</strong></p>
        </div>

        <!-- CTA Final -->
        <div class="cta-section">
            <h2 style="margin-bottom: 20px;">🔥 Não Perca Esta Oportunidade!</h2>
            <p style="font-size: 1.2em; margin-bottom: 30px;">Clique agora e tenha em mãos o Mapa da Loja Pronta. O guia que vai transformar o seu sonho da loja própria em realidade — sem perda de tempo e sem risco.</p>
            
            <a href="#LINK_KIWIFI_AQUI" class="cta-button" id="cta-button">
                🛒 QUERO MEU MAPA DA LOJA PRONTA AGORA!
            </a>
            
            <p style="margin-top: 20px; font-size: 0.9em; opacity: 0.9;">
                ✅ Acesso imediato após o pagamento<br>
                ✅ Garantia de 7 dias<br>
                ✅ Suporte via WhatsApp
            </p>
        </div>

        <!-- Rodapé -->
        <div style="text-align: center; margin-top: 40px; padding: 20px; background-color: #f8f9fa; border-radius: 10px;">
            <p style="color: #666; font-size: 0.9em;">
                © 2024 Mapa da Loja Pronta. Todos os direitos reservados.<br>
                Este produto é comercializado com garantia de satisfação de 7 dias.
            </p>
        </div>
    </div>

    <script>
        // Adiciona efeito de clique no botão CTA
        document.getElementById('cta-button').addEventListener('click', function(e) {
            // Aqui você pode adicionar tracking de conversão se necessário
            console.log('CTA clicado - redirecionar para Kiwifi');
        });

        // Efeito de scroll suave
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
    </script>
</body>
</html>
