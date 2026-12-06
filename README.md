# Camera Link

Teste de câmera para fotos pessoais, com prévia e salvamento voluntário em IndexedDB no navegador.

- `index.html`: captura, prévia, escolha de salvar ou descartar.
- `view-images.html`: galeria local com contador, aviso de lista vazia e exclusão individual.
- Nenhuma fotografia é enviada a servidor. Não há sincronização entre dispositivos.
- Use o mesmo navegador, perfil e endereço para acessar as fotos. Limpar os dados do site pode apagar a galeria. O armazenamento não substitui autenticação em dispositivos compartilhados.

## Segurança

A integração legada com JSONBin foi desativada. Credenciais anteriormente publicadas devem ser revogadas no painel do provedor, pois podem permanecer no histórico Git. Torne privados os registros legados e avalie a retenção apenas de dados próprios ou coletados com consentimento. Não coloque chaves privadas em HTML público.
