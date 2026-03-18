# infra-automation-pipeline

![GitLab](https://img.shields.io/badge/GitLab-FC6D26?style=flat&logo=gitlab&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat&logo=jenkins&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white)
![FreeIPA](https://img.shields.io/badge/FreeIPA-003A6E?style=flat&logoColor=white)

Pipeline de automação de infraestrutura construído e utilizado em ambiente de produção. Esse projeto documenta a arquitetura e o fluxo completo de deploy automatizado em servidores Linux, desde o desenvolvimento da role até a execução nos hosts finais com autenticação centralizada via FreeIPA.

---

## Visão geral

A esteira foi projetada pra eliminar deploys manuais em servidores Linux, padronizar configurações de ambiente e centralizar o controle de acesso. O resultado é um processo reproduzível, auditável e seguro — qualquer alteração passa pelo pipeline antes de chegar aos hosts.

![Arquitetura da pipeline](docs/architecture.png)

---

## Como funciona

**1. Desenvolvimento da role no servidor Ansible**

Cada automação é estruturada como uma role Ansible dentro do servidor dedicado. A estrutura de cada role segue o padrão:

```
/etc/ansible/roles/<nome-da-role>/
├── tasks/
│   └── main.yml            ← tarefas da automação
├── jenkinsfile/
│   └── Jenkinsfile         ← definição do pipeline Jenkins
├── playbooks/
│   └── <nome-da-role>.yml  ← playbook de entrada
├── files/
│   └── ...                 ← arquivos estáticos copiados para os hosts
└── vars/
    └── main.yml            ← variáveis específicas da role
```

**2. Teste local com dry run antes do commit**

Antes de qualquer commit, a role é validada localmente com `--check` — o Ansible simula a execução completa sem aplicar nada nos hosts, reportando o que seria alterado:

```bash
ansible-playbook -i <host>, \
  /etc/ansible/roles/<nome-da-role>/playbooks/<nome-da-role>.yml \
  --check -v
```

O `-v` é usado por padrão para acompanhar a execução. Em caso de erro, `-vvv` fornece mais detalhes para debug.

Somente após o dry run passar sem erros a role é commitada e enviada pro GitLab.

**3. Commit e push pro GitLab**

Após validada, toda a estrutura da role — tasks, Jenkinsfile, playbook, arquivos e variáveis — é versionada e enviada pro GitLab.

**4. Configuração da job no Jenkins**

Para cada role é criada uma job no Jenkins com as seguintes configurações:

- **Definition:** Pipeline script from SCM
- **SCM:** Git
- **Repository URL:** URL do repositório GitLab
- **Credentials:** usuário e senha do GitLab configurados no Jenkins
- **Script Path:** `roles/<nome-da-role>/jenkinsfile/jenkinsfile`

**5. Execução do pipeline**

Ao rodar a job, o Jenkins busca o Jenkinsfile no GitLab, acessa o servidor Ansible via SSH usando a chave gerenciada pelo FreeIPA e executa o playbook no host de destino:

```bash
cd /etc/ansible && ansible-playbook -i ${TARGET_HOST}, \
  roles/<nome-da-role>/playbooks/<nome-da-role>.yml \
  -l ${TARGET_HOST}
```

O `TARGET_HOST` é passado como parâmetro na execução — a mesma job consegue rodar em qualquer host sem precisar criar uma job por servidor.

---

## Fluxo completo

```
  Desenvolvedor
       │
       │ desenvolve e testa com dry run (--check -v)
       ▼
  Servidor Ansible
  /etc/ansible/roles/<role>/
  ├── tasks/main.yml
  ├── jenkinsfile/Jenkinsfile
  ├── playbooks/<role>.yml
  ├── files/
  └── vars/main.yml
       │
       │ git commit + push
       ▼
    GitLab
  (repositório versionado)
       │
       │ job executada manualmente ou via trigger
       ▼
    Jenkins
  (busca Jenkinsfile no GitLab)
       │
       │ SSH com chave FreeIPA
       ▼
  Servidor Ansible
  (executa ansible-playbook com TARGET_HOST)
       │
       │ SSH com chave FreeIPA
       ▼
  ┌────────────┬────────────┬────────────┐
  │  Host 01   │  Host 02   │  Host N    │
  │  Linux     │  Linux     │  Linux     │
  └────────────┴────────────┴────────────┘
```

---

## Stack

| Ferramenta | Função |
|---|---|
| GitLab | Versionamento das roles, playbooks e Jenkinsfiles |
| Jenkins | Orquestração do pipeline e execução das jobs |
| Ansible | Automação de configuração nos hosts Linux |
| FreeIPA | Gerenciamento centralizado de identidade e autenticação SSH |

---

## Inventory e resolução de hosts

O Ansible precisa saber como chegar nos hosts de destino. Existem duas abordagens, cada uma adequada a um cenário diferente.

**Arquivo de inventory estático**

Adequado para ambientes menores onde os hosts são conhecidos e mudam pouco. Os hosts são listados manualmente em grupos:

```ini
# inventory/hosts

[webservers]
servidor-web-01.dominio.com
servidor-web-02.dominio.com

[dbservers]
servidor-db-01.dominio.com

[all:vars]
ansible_user=ansible
ansible_ssh_private_key_file=/home/ansible/.ssh/id_rsa
```

A limitação dessa abordagem é clara: cada novo host precisa ser adicionado manualmente ao arquivo. Em ambientes com dezenas ou centenas de servidores isso se torna insustentável.

**DNS nativo do FreeIPA (abordagem adotada neste projeto)**

O FreeIPA inclui um servidor DNS integrado. Ao registrar as VMs Linux no FreeIPA durante o provisionamento, elas ganham automaticamente um registro DNS. O servidor Ansible é configurado para usar o DNS do FreeIPA como resolver, o que permite passar o hostname diretamente no comando sem necessidade de arquivo de inventory:

```bash
ansible-playbook -i servidor-web-01.dominio.com, \
  roles/<nome-da-role>/playbooks/<nome-da-role>.yml \
  -l servidor-web-01.dominio.com
```

A vírgula após o hostname é obrigatória — sem ela o Ansible interpreta o valor como um arquivo de inventory em vez de um host inline.

Essa abordagem elimina a manutenção manual do inventory. Qualquer VM registrada no FreeIPA já está automaticamente acessível pelo Ansible, tornando o processo escalável independente do volume de hosts.

---

## Estrutura do repositório

```
infra-automation-pipeline/
├── README.md
├── docs/
│   └── architecture.png
├── inventory/
│   └── hosts.example              ← exemplo de inventory estático
└── roles/
    └── example-role/              ← exemplo genérico
        ├── tasks/
        │   └── main.yml           ← tarefas da automação
        ├── jenkinsfile/
        │   └── Jenkinsfile        ← definição do pipeline Jenkins
        ├── playbooks/
        │   └── example-role.yml   ← playbook de entrada
        ├── files/
        │   └── example.conf       ← arquivos estáticos copiados para os hosts
        └── vars/
            └── main.yml           ← variáveis específicas da role
```

---

## Exemplo de Jenkinsfile

```groovy
pipeline {
    agent any

    parameters {
        string(name: 'TARGET_HOST', defaultValue: '', description: 'Host de destino')
    }

    environment {
        ANSIBLE_HOST_KEY_CHECKING = 'False'
    }

    stages {
        stage('Validação') {
            steps {
                sh 'ansible-lint roles/example-role/tasks/main.yml'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    cd /etc/ansible && ansible-playbook \
                    -i ${TARGET_HOST}, \
                    roles/example-role/playbooks/example-role.yml \
                    -l ${TARGET_HOST}
                '''
            }
        }
    }

    post {
        success {
            echo "Deploy concluído com sucesso em ${TARGET_HOST}."
        }
        failure {
            echo "Falha no deploy em ${TARGET_HOST}."
        }
    }
}
```

---

## Exemplo de role Ansible

```yaml
# roles/example-role/tasks/main.yml

- name: Garante que o pacote está instalado
  ansible.builtin.package:
    name: "{{ package_name }}"
    state: present

- name: Copia arquivo de configuração para o host
  ansible.builtin.copy:
    src: example.conf
    dest: /etc/example/example.conf
    owner: root
    group: root
    mode: '0644'

- name: Garante que o serviço está rodando
  ansible.builtin.service:
    name: "{{ service_name }}"
    state: started
    enabled: true
```

```yaml
# roles/example-role/vars/main.yml

package_name: example-package
service_name: example-service
```

```yaml
# roles/example-role/playbooks/example-role.yml

- name: Executa example-role
  hosts: all
  become: true
  roles:
    - example-role
```

---

## Decisões técnicas

**Por que FreeIPA para autenticação?**
Centralizar o gerenciamento de usuários e chaves SSH no FreeIPA elimina credenciais distribuídas em múltiplos servidores. Revogar acesso ou rotacionar uma chave acontece em um único ponto e propaga automaticamente pra todos os hosts.

**Por que DNS do FreeIPA em vez de inventory estático?**
O inventory estático exige manutenção manual a cada novo host adicionado ao ambiente. Com o DNS nativo do FreeIPA, qualquer VM registrada no domínio já está automaticamente acessível pelo Ansible — sem editar arquivos, sem risco de hosts desatualizados no inventory.

**Por que o Jenkinsfile versionado dentro da própria role?**
Manter o Jenkinsfile junto com a role garante que pipeline e automação evoluem juntos. Qualquer mudança no processo de deploy é rastreável no mesmo histórico do código que ela afeta.

**Por que `TARGET_HOST` como parâmetro?**
Uma única job Jenkins consegue rodar em qualquer host da infraestrutura sem duplicação. Isso reduz a quantidade de jobs a manter e torna o processo mais escalável — adicionar um novo host não exige criar uma nova job.

**Por que dry run antes do commit?**
Rodar `--check -v` localmente antes de commitar garante que a role funciona como esperado sem aplicar nada nos hosts. Erros são identificados na estação de desenvolvimento, não em produção.

**Por que separar `files/` e `vars/` em pastas dedicadas?**
Manter arquivos estáticos em `files/` e variáveis em `vars/` segue as boas práticas de organização do Ansible e facilita a manutenção — qualquer pessoa que entrar na role consegue localizar rapidamente o que precisa alterar sem precisar ler o código das tasks.

**Por que Ansible e não scripts shell?**
Idempotência. Um playbook Ansible pode ser executado múltiplas vezes sem efeitos colaterais — se o estado desejado já foi atingido, nada muda. Scripts shell não oferecem essa garantia por padrão.

---

## Sobre o projeto

Pipeline construído e operado em ambiente de produção como parte do trabalho de Analista de Infraestrutura. Este repositório documenta a arquitetura e disponibiliza exemplos genéricos — dados sensíveis, IPs e configurações específicas do ambiente foram omitidos intencionalmente.

**Marco Antonio Frederico**
[LinkedIn](https://www.linkedin.com/in/marcofrederico) · [GitHub](https://github.com/marcofrederico)

---

## Licença

MIT
