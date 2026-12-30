# GuardFire

Sistema web de apoio ao combate a incêndios, pensado para o trabalho dos bombeiros.

## O que tem

- Login com sessão em PHP
- Mapa com focos de incêndio (Leaflet e OpenStreetMap)
- Chamados de emergência
- Relatórios, com página de detalhes
- Comunicação, central de mensagens e envio de denúncias com foto
- Página de prevenção
- Clima atual, pela API do OpenWeatherMap
- Gráfico em Python com dados simulados (`grafico.py`)

## Tecnologias

PHP, JavaScript, HTML, CSS, Leaflet e Python (Matplotlib e NumPy).

## Como rodar

Precisa do PHP instalado.

```bash
git clone https://github.com/mvitoriaaa/GuardFire.git
cd GuardFire
mkdir uploads
php -S localhost:8000
```

Abra `http://localhost:8000/login.php`. O usuário de demonstração está em `login.php`.

**Clima:** crie uma chave gratuita no [OpenWeatherMap](https://openweathermap.org/api) e coloque em `script_ic.js`, só no seu computador. Sem ela, o clima aparece como indisponível.

Projeto de demonstração: não há banco de dados.

---

Mais projetos no meu [portfólio](https://portifolio-arkill.vercel.app).
