# Estudo de caso: Ransomware WannaCry (2017)

## Visão Geral e Contexto
O ataque cibernético do modelo **Ransomware WannaCry** aconteceu no dia **12 de maio de 2017** e tomou uma proporção global. O ataque durou apenas algumas horas até ser temporariamente neutralizado, porém ainda causou grande estrago, afetando mais de **200 mil computadores em cerca de 150 países**. 

O **WannaCry** consiste em um **ransomware de criptografia** (malware que criptografa os arquivos ou bloqueia o sistema da vítima, impedindo o acesso aos dados) usado por cibercriminosos para extorquir dinheiro. Ele criptografa arquivos importantes e impede que o usuário os leia ou bloqueia o acesso ao computador. Nesse caso, o ataque teve como alvo uma **vulnerabilidade em versões antigas do sistema operacional Windows**, o malware criptografou dados de empresas e instituições, exigindo resgates em Bitcoin para liberar os arquivos. 

Algumas vítimas incluem **Telefónica (empresa espanhola de telefonia móvel), FedEx, Honda, Nissan, e o Serviço Nacional de Saúde (NHS) do Reino Unido**. 

## Ambiente Afetado
O ataque afetou principalmente os computadores que utilizavam o **sistema operacional Microsoft Windows**, dentre eles Windows 7, Windows XP e Windows Server 2008, que eram amplamente utilizados em sistemas corporativos. 

A ausência de atualizações de segurança regulares é comum em muitos desses ambientes, fazendo com que os computadores ficassem ainda **mais expostos a vulnerabilidades e ataques cibernéticos**. Além disso, muitos ambientes afetados também não possuíam políticas de **backup de dados**, o que tornava a recuperação de algumas informações ainda mais difícil ou quase impossível, isso fez com que o prejuízo do ataque aumentasse ainda mais. 

## Vetor de Ataque
Os cibercriminosos responsáveis pelo ataque se aproveitaram de uma **deficiência no sistema operacional Microsoft Windows** usando um hack que, supostamente, foi desenvolvido pela **Agência de Segurança Nacional dos Estados Unidos**. Conhecido como **EternalBlue**, esse hack se tornou público por um grupo de hackers chamado **Shadow Brokers** antes do ataque do **WannaCry**.

A Microsoft lançou uma **correção de segurança que protegia os sistemas de usuários contra esse exploit quase dois meses antes do início do ataque** do ransomware WannaCry. Infelizmente, a maioria das pessoas e organizações **não atualizam regularmente seus sistemas operacionais** e assim, ficaram expostas ao ataque.

A vulnerabilidade explorada estava no protocolo **SMB (Server Message Block)**, utilizado para compartilhamento de arquivos em rede. Por meio do **exploit** (um software, um bloco de dados ou uma sequência de comandos que se aproveita de um bug ou vulnerabilidade em um aplicativo ou sistema) EternalBlue, conseguiam **executar códigos em sistemas vulneráveis** sem a necessidade de autenticação, o que tornava o ataque muito eficiente. 

## Cadeia do Ataque
Inicialmente, o malware **varria as redes** procurando computadores com a porta 445 aberta, que era utilizada pelo protocolo SMB. Quando identificava uma máquina vulnerável, o malware utilizava **o exploit EternalBlue** e assim conseguiam acesso ao sistema. 

Para garantir o controle, era instalado o backdoor **DoublePulsar** (método de contornar a segurança normal de um sistema ou dispositivo para garantir acesso remoto não autorizado), que servia de ponte para a execução final do ransomware. Depois, executavam o **ransomware chamado de WannaCry** e os arquivos que estavam nos computadores afetados eram **criptografados imediatamente**. Foram usados algoritmos de criptografia forte como o **RSA-2048** e **AES-128**, enquanto ao mesmo tempo, tentava infectar todos os outros dispositivos conectados na mesma rede, tornando o ataque muito mais rápido.

## Impacto
O WannaCry teve um grande impacto em organizações em todo o mundo, infectando mais de **230.000 computadores** e causando danos no valor de **bilhões de dólares**. 

Ele teve um efeito particularmente devastador nas organizações do **setor da saúde**, incluindo o National Health Service (NHS) do Reino Unido. O ataque resultou em **equipamentos e sistemas críticos se tornando inoperáveis ou indisponíveis**, o que levou ao fechamento de salas de emergência e dispositivos que **salvam vidas**. Além disso, **ambulâncias mudaram de rota e deixaram de atender pessoas que precisavam de cuidados urgentes**. O custo estimado para o NHS foi de esmagadores **92 milhões de euros** após 19 mil consultas terem sido canceladas como resultado do ataque.

À medida que o ransomware se disseminou para fora da Europa, estima-se que as perdas causadas por esse crime cibernético tenham somado **US$ 4 bilhões em todo o mundo**.

## Resposta e Recuperação
Os invasores normalmente pediam para que as vítimas pagassem **US$300 ou US$600 em bitcoin** dentro de três dias após seu dispositivo ser infectado, caso contrário, os arquivos seriam deletados permanentemente. Porém, as vítimas foram aconselhadas a **não ceder a pressão**, pois não havia nenhuma garantia que invasores realmente iriam descriptografar os dados e seria difícil para os cibercriminosos associar o pagamento ao computador de um usuário em específico. 

Após um dia, o pesquisador de malware **Marcus Hutchins** descobriu um kill switch no código: antes de executar, o WannaCry consultava um domínio, porém, esse site **não existia**. Então, ele registrou o domínio, impedindo que os computadores afetados continuassem espalhando o malware. 

## Lições Aprendidas
O ataque WannaCry evidenciou a importância de manter as máquinas, tanto pessoais quanto corporativas, **regularmente atualizadas**, garantindo a proteção do computador contra possíveis malwares que se aproveitam de falhas de segurança. Além disso, reforça que fazer o **backup dos dados** guardados nos computadores e sistemas é imprescindível e deve ser feito periodicamente. 

Por fim, como lição principal, é possível citar que adotar **boas práticas de segurança da informação** pode prevenir ataques cibernéticos e evitar grandes prejuízos.  

### Referências
- Kaspersky. Ransomware WannaCry: tudo o que você precisa saber. Disponível em: https://www.kaspersky.com.br/resource-center/threats/ransomware-wannacry;
- Fortinet. WannaCry ransomware attack. Disponível em: https://www.fortinet.com/br/resources/cyberglossary/wannacry-ransomware-attack; 
- Akamai. What is WannaCry ransomware. Disponível em: https://www.akamai.com/pt/glossary/what-is-wannacry-ransomware; 
- Cloudflare. O que foi o ataque de ransomware WannaCry?. Disponível em: https://www.cloudflare.com/pt-br/learning/security/ransomware/wannacry-ransomware/; 
- Cybersecurity and Infrastructure Security Agency (CISA). Indicators associated with WannaCry ransomware. Disponível em: https://www.cisa.gov/news-events/alerts/2017/05/12/indicators-associated-wannacry-ransomware.
