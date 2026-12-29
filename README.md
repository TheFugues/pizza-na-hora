# 🍕 Pizza na Hora — Protótipo Conceitual de Segurança Camuflada

> Um conceito de módulo de proteção discreta pensado para ser integrado a super-apps do dia a dia (como delivery e mobilidade), ajudando vítimas de violência doméstica a pedirem socorro sem levantar suspeitas.

## 🎯 O Problema
Apps tradicionais de botão do pânico exigem que a vítima baixe um aplicativo visível e suspeito. Em situações de risco real, onde o agressor monitora o celular ou é próximo à rede de segurança, isso pode gerar retaliação imediata.

## 💡 A Proposta
Em vez de criar um app isolado, o **Pizza na Hora** demonstra como uma camada de segurança pode viver *dentro* de um aplicativo comum:
- **Camuflagem total:** Interface idêntica a um app de pizzaria.
- **Gatilho discreto:** Acesso às configurações privadas por gesto oculto (segurar a logo por 2s ou tocar 3x no endereço).
- **Ação em segundo plano:** Envio de localização em tempo real (GPS) e captação de áudio ambiente para um contato de confiança, disfarçado de tela de rastreio de pedido.
- **Cancelamento protegido:** Exige um PIN configurado pela própria pessoa.

## 🖥️ Telas do Protótipo
- **Delivery (Camuflagem):** `assets/home.png` *(ajuste os nomes se necessário)*
- **Configurações Privadas:** `assets/config.png`
- **Alerta Ativo:** `assets/alerta.png`

## 🚀 Como testar localmente
1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` diretamente no navegador (ou use a extensão *Live Server* no VS Code).
3. Para testar o fluxo completo, autorize o acesso à localização e ao microfone nas **Configurações Secretas**.

---
*Aviso: Este projeto é um protótipo conceitual e acadêmico, sem integração com serviços públicos de emergência (190).*