Um dos recursos oferecidos pelo Amadeus é a possibilidade de realizar web conferências através da aplicação de software livre e código aberto multiplataforma para voz, videoconferência e mensageiro instantâneo [Jitsi](https://jitsi.org/). Este artigo demonstra como configurar essa integração, além de mostrar os passos para efetivamente criar e acessar uma web conferência através do Amadeus.

# Configurando o Jitsi no Amadeus

A integração com o Jitsi é através da [IFrame API](https://jitsi.github.io/handbook/docs/dev-guide/dev-guide-iframe/), de modo que a única configuração necessária a fazer no Amadeus depois de sua instalação é fornecer a url da implantação do Jitsi que você irá utilizar. Para isso, basta seguir os seguintes passos:

1. Acesse a página de configurações de web conferência através do botão no topo da página:
![amadeus_1](https://github.com/amadeusproject/amadeuslms/assets/5719854/959b4778-9daf-4e59-a4e8-7b70fd31bcbf)
2. Coloque o domínio da implantação do Jitsi a ser utilizada no campo de texto. Note-se que o endereço digitado não deve conter `http://www`, sendo apenas o domínio em si.
![image](https://github.com/amadeusproject/amadeuslms/assets/5719854/c499fb5c-aac0-4a7a-a339-8b4903ea65bb)
3. Clique em salvar.

Após isso, o Amadeus está pronto para a realização de web conferências através do Jitsi.

## Considerações sobre o domínio do Jitsi

Na própria documentação do Jitsi é fornecido o domínio de uma implementação do Jitsi que pode ser utilizada na integração com outras aplicações, o `meet.jit.si`. No entanto, essa implementação passou a requerer que os usuários possuam uma coonta no próprio Jitsi e façam login antes de acessar uma videoconferência, saindo do ambiente em que ele foi integrado para isso. Para resolver essa questão existem duas alternativas:

- Utilizar o [Jitsi as a Service](https://jaas.8x8.vc/), que fornece para você uma implementação personalizada do Jitsi, além de um dashboard com algumas métricas de uso, sendo cobrado pelo número de usuários ativos no mês;

- Fazer sua própria [implantação do Jitsi](https://jitsi.github.io/handbook/docs/category/deployment). Nesse caso, você precisará de uma máquina para servir de servidor para o Jitsi (podendo ser a mesma do Amadeus, dependendo das configurações dela) e um domínio para que a implantação possa ser acessada externamente.

Em ambos os casos, você terminará com um endereço web (domínio) para ser colocado no painel de confiuração no Amadeus (como demonstrado acima), sem precisar fazer nenhuma outra alteração para o funcionamento.


# Criando uma web conferência

Nessa seção é demonstrado como você pode criar um recurso de web conferência no Amadeus.

## Pré-condições

Antes de criar um recurso de web conferência, é necessário se atentar a essas pré-condições:
- Seu usuário deve possuir o perfil de **Administrador** do sistema, **Coordenador** da categoria a qual o assunto está vinculado ou **Professor** responsável pelo assunto que irá abrigar a web conferência;

- 

