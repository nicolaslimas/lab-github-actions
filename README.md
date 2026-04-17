- Por que a Secret aparece como *** e a variável aparece normalmente?

Porque o GitHub mascara automaticamente os secrets por segurança, evitando que informações sensíveis (como tokens e senhas) apareçam nos logs.

Já as variáveis (vars) não são consideradas sensíveis, então aparecem normalmente.

- O job deploy_app consegue ler BUILD_VERSION do build_app?

Não.

Porque cada job roda em um ambiente isolado (runner diferente), e as variáveis definidas em um job não são compartilhadas automaticamente com outros jobs.
