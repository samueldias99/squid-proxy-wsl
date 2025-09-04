Configuração e Depuração de Servidor Proxy Squid no WSL2 para Filtragem de Conteúdo
Este repositório documenta a jornada de configuração de um servidor proxy Squid, uma ferramenta poderosa para filtragem e controle de tráfego web. O projeto foi desenvolvido em um ambiente Ubuntu 24.04 LTS (WSL2), e o principal objetivo foi aprender a configurar e depurar um serviço de rede a partir da linha de comando.

A experiência real de resolução de problemas foi a parte mais valiosa do processo, demonstrando a importância da persistência e da leitura atenta de logs para diagnosticar e corrigir falhas.

Habilidades Técnicas
Administração de Serviços: Uso do systemd (systemctl) para gerenciar o ciclo de vida do serviço Squid.

Linha de Comando (CLI): Proficiência em comandos essenciais do Linux como sudo, nano, rm, chmod, chown e cp.

Redes: Compreensão do conceito de servidor proxy, sua função de intermediar requisições e a importância do controle de acesso.

Segurança: Implementação de regras de controle de acesso (ACLs) para aplicar políticas de segurança de conteúdo. Entendimento do princípio de "negar por padrão" (deny all).

Depuração: Análise e interpretação de logs de erro do Squid e do systemd para identificar e resolver problemas de configuração e permissões.

A Jornada de Depuração: Um Estudo de Caso
A configuração inicial do Squid apresentou uma série de erros, cada um exigindo uma abordagem metódica para ser resolvido.

Problema 1: Erro Fatal de Autenticação (FATAL: Authentication helper program)
O serviço Squid não iniciava porque o arquivo de configuração estava tentando usar um programa de autenticação (basic_ncsa_auth) que não existia no sistema.

Diagnóstico: O log de erro apontou diretamente para a falta do arquivo .../basic_ncsa_auth.

Solução: As linhas de configuração relacionadas à autenticação foram removidas ou comentadas, incluindo auth_param e a ACL autenticados, já que a autenticação de usuário não era necessária para este projeto.

Problema 2: Acesso Negado (403 Forbidden)
Após a remoção dos erros de autenticação, o navegador passou a receber um erro 403 Forbidden, mesmo com o serviço Squid rodando.

Diagnóstico: A lógica padrão do Squid é "negar por padrão" (http_access deny all). Minhas regras de permissão não estavam sendo executadas antes da regra de negação geral.

Solução: As regras http_access allow foram movidas para o topo da seção de ACLs, garantindo que o acesso fosse permitido para a rede local antes de qualquer negação.

Problema 3: Erros de Sintaxe e Permissões
No processo de correção, surgiram problemas menores de sintaxe e permissão que impediam o serviço de iniciar.

Sintaxe: Um erro no refresh_pattern (FATAL: Bungled ...) foi corrigido, garantindo a sintaxe correta do comando.

Permissões: O diretório de cache (/var/spool/squid) estava com permissões incorretas, causando falha na inicialização. O problema foi resolvido com sudo chown -R proxy:proxy /var/spool/squid, garantindo que o usuário proxy (dono do serviço) tivesse permissão para escrever.

Configuração Final do Servidor Proxy
Após a depuração, a configuração final do squid.conf ficou limpa e funcional, demonstrando uma compreensão clara da estrutura do arquivo e da ordem de processamento das regras.

http_port 3128
cache_dir ufs /var/spool/squid 1600 16 256

# ACLs e Regras de Acesso
# A ordem é crucial. As permissões vêm antes das negações.

# Permite acesso para redes locais
acl localnet src 10.0.0.0/8
acl localnet src 172.16.0.0/12
acl localnet src 192.168.0.0/16
http_access allow localnet

# Nega acesso a sites específicos
acl sites-bloqueados url_regex -i "/etc/squid/regras/bloqueados"
http_access deny sites-bloqueados

# Permite acesso a sites específicos
acl sites-liberados url_regex -i "/etc/squid/regras/liberados"
http_access allow sites-liberados

# Regra padrão de negação: nega todo o resto
http_access deny all
http_access allow all
icp_access allow all
miss_access allow all

visible_hostname proxy.tidahora.com.br
error_directory /usr/share/squid/errors/pt-br
cache_effective_user proxy
coredump_dir /var/spool/squid
Conclusão
Este projeto demonstra mais do que apenas a capacidade de instalar um software: ele destaca a habilidade de diagnosticar, analisar e resolver problemas complexos. Cada erro enfrentado e corrigido foi uma etapa de aprendizado que solidificou a compreensão dos princípios de rede, administração de sistemas e segurança.
