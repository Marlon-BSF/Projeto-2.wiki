# Diagrama de Casos de Uso
![image](https://github.com/Marlon-BSF/Projeto-2/assets/143034525/88b98c68-9768-42a6-b747-392a2b4f692c)
## UC1-Buscar URLs
### Fluxo Principal
1. O usuário insere a lista de URLs.
2. O sistema cria uma lista de URLs para serem baixadas da internet.
3. O sistema fornece o endereço IP do Host que deve ser buscado.
4. O sistema verifica se o conteúdo da página já foi visto.
5. O conteúdo da página buscada é baixado.
6. O conteúdo baixado é armazenado em cache.
7. A página é mostrada para o usuário.
### Fluxo Alternativo
4.1. Caso já tenha visto, o sistema oferece a página já registrada e ignora a nova.
> 4.2. Pula para o passo 7.
### Fluxo de Exceção
1.1. O usuário não insere URL.
