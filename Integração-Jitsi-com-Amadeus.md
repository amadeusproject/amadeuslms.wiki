Um dos recursos oferecidos pelo Amadeus é a possibilidade de realizar web conferências através da aplicação de software livre e código aberto multiplataforma para voz, videoconferência e mensageiro instantâneo [Jitsi](https://jitsi.org/). Este artigo demonstra como configurar essa integração, além de mostrar os passos para efetivamente criar e acessar uma web conferência através do Amadeus. O conteúdo foi elaborado por Erik Zambom e contou com apoio da Comunidade do Software Público e-Cidade.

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


# Acessando o Jitsi a partir do Amadeus

Nessa seção é demonstrado como você pode acessar um recurso de web conferência no Amadeus.

## Pré-condições

Antes de criar um recurso de web conferência, é necessário se atentar a essas pré-condições:
- Seu usuário deve possuir o perfil de **Administrador** do sistema, **Coordenador** da categoria a qual o assunto está vinculado ou **Professor** responsável pelo assunto que irá abrigar a web conferência;

- Um ambiente virtual de um assunto que possui pelo menos um tópico criado.

## Criação da web conferência

Para criar uma web conferência, você deve acessar um assunto no qual você tenha permissões de gerenciamento, podendo ser feito a partir da própria tela inicial do Amadeus. Basta escolher o assunto e clicar no botão "acessar assunto"

![amadeus_2](https://github.com/amadeusproject/amadeuslms/assets/5719854/87c7c929-e704-4609-812e-cf54764f2ef0)

Dentro do assunto desejado, acesse o tópico que comportará a web conferência e clique no botão "adicionar recurso"

![amadeus_3](https://github.com/amadeusproject/amadeuslms/assets/5719854/2007e99b-2ee0-4641-be7c-8d812e79f147)

Na lista suspensa, clique em "Web conferência"

![amadeus_4](https://github.com/amadeusproject/amadeuslms/assets/5719854/8bcfc0d6-5a2e-4bba-a2e1-d1359f09b8ba)

Na tela que se segue, você deverá preencher algumas informações básicas sobre a web conferência. Obrigatoriamente deverá ser informado um **título** para o recurso e o **período** que esse recurso estará disponível para o acesso dos estudantes (data e hora de início e fim).

Além dessas informações, é possível adicionar um texto de apresentação para o recurso, bem como uma breve descrição do que se poderá encontrar nele e algumas tags para melhor identificação e facilidade na pesquisa pelo recurso. Também é possível restringir o acesso para apenas alguns estudantes (por padrão todos os estudantes do assunto irão poder acessar), definir que a conferência seja exibida em uma janela à parte (sem a interface do Amadeus) e alterar a visibilidade do recurso (recursos invisíveis não aparecem para estudantes).

![amadeus_5](https://github.com/amadeusproject/amadeuslms/assets/5719854/239a62d1-df41-4f4b-8b07-924856612285)

Após preencher os campos, basta clicar em "salvar" ao final da página.

![amadeus_6](https://github.com/amadeusproject/amadeuslms/assets/5719854/4dbedae2-c74f-489e-b3f0-a62249702d08)

Em caso de sucesso no cadastro, o sistema irá te redirecionar para a página do recurso. Caso algum problema aconteça, você permanecerá na mesma página e mensagens descrevendo os possíveis erros aparecerão no formulário.

![amadeus_7](https://github.com/amadeusproject/amadeuslms/assets/5719854/239c1aaa-9ca8-45a2-8cb2-ad2d0b0bba51)

## Acessando uma web conferência

Para acessar uma web conferência, basta entrar no assunto em que ela se encontra, navegar até o tópico e, na lista de recursos, clicar na web conferência.

![amadeus_8](https://github.com/amadeusproject/amadeuslms/assets/5719854/05563690-cf76-4882-b126-670f8db3cbf3)

Você será direcionado para a página do recurso de web conferência, onde poderá ver mais detalhes da mesma, como a descrição, a apresentação e o período de acesso. Nessa tela, se a data estiver dentro do período estipulado para acesso do recurso, você também encontrará um botão "participar".

![amadeus_9](https://github.com/amadeusproject/amadeuslms/assets/5719854/a559b82d-3194-4c98-be05-6d4ec46c8000)

Ao clicar nesse botão, você será direcionado para a tela da conferência em si, onde você poderá fazer configurações extras antes de entrar na chamada (como alterar o nome de exibição, ligar/desligar áudio e vídeo, etc).

![amadeus_10](https://github.com/amadeusproject/amadeuslms/assets/5719854/fcdaa769-4f26-422a-a48b-702e89982e30)

Ao término da chamada (ou se você sair dela antes), você será direcionado novamente para a página do recurso, podendo acessá-lo novamente caso o mesmo ainda esteja ativo.