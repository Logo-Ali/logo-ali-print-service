# Logo Ali — Print Service

Servidor de impressão local para o painel administrativo da **Logo Ali**. O executável `PrinterServerApp.exe` roda em segundo plano na máquina do operador e recebe comandos de impressão enviados pelo painel web, disparando-os diretamente para a impressora configurada sem intervenção manual.

---

## Como funciona

```
Painel Administrativo (web)
        │
        │  HTTP (localhost)
        ▼
PrinterServerApp.exe   ──►   Impressora local / de rede
```

1. O painel detecta que uma impressão precisa ser feita (pedido, etiqueta, comprovante etc.).
2. Envia a solicitação para o servidor local via HTTP.
3. O `PrinterServerApp.exe` recebe o payload, formata o documento e envia para a impressora.

---

## Requisitos

- Windows 10 ou superior
- Impressora instalada e configurada no Windows
- Painel administrativo Logo Ali com acesso à URL local do serviço
- Porta **local** disponível (padrão: verifique as configurações do painel)

---

## Instalação

1. Copie o arquivo `PrinterServerApp.exe` para uma pasta de sua preferência, por exemplo:
   ```
   C:\LogoAli\PrintService\PrinterServerApp.exe
   ```

2. Execute o arquivo como **Administrador** na primeira vez para permitir que o Windows autorize a escuta na porta local.

3. Se o Windows Defender ou outro antivírus bloquear o executável, adicione uma exceção para o arquivo.

---

## Execução manual

Dê um duplo clique em `PrinterServerApp.exe` ou execute pelo terminal:

```powershell
.\PrinterServerApp.exe
```

O processo ficará ativo na barra de tarefas ou em segundo plano enquanto o painel estiver em uso.

---

## Execução automática na inicialização do Windows (recomendado)

Para que o serviço inicie automaticamente com o Windows:

1. Pressione `Win + R`, digite `shell:startup` e pressione Enter.
2. Crie um atalho do `PrinterServerApp.exe` nessa pasta.

Ou via Agendador de Tarefas para execução sem janela visível:

1. Abra o **Agendador de Tarefas** (`taskschd.msc`).
2. Crie uma nova tarefa básica com o gatilho **Ao fazer logon**.
3. Defina a ação como iniciar o programa `PrinterServerApp.exe`.
4. Marque **Executar com privilégios mais altos** se necessário.

---

## Solução de problemas

| Problema | Causa provável | Solução |
|---|---|---|
| Impressão não dispara | Serviço não está rodando | Verifique se `PrinterServerApp.exe` está em execução no Gerenciador de Tarefas |
| Porta bloqueada | Firewall do Windows | Adicione uma regra de entrada para a porta usada pelo serviço |
| Impressora não encontrada | Impressora offline ou nome errado | Verifique o nome da impressora nas configurações do Windows |
| Antivírus bloqueia o .exe | Falso positivo | Adicione o arquivo à lista de exclusões do antivírus |

---

## Suporte

Para dúvidas ou problemas, entre em contato com a equipe técnica da **Logo Ali**.
