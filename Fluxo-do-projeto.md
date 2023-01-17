Abaixo o fluxo do projeto em execução simultânea. Neste diagrama é possível acompanhar quais são as etapas executadas por vez em alternância. As setas indicam os semáforos e entre o `encoder` e o `decoder` há duas regiões de memória para ambos compartilharem dados: uma criada pelo `encoder` para enviar dados ao `decoder` e uma criada pelo `decoder` para devolver informações ao `encoder`.

![fluxo-do-projeto](https://user-images.githubusercontent.com/102881479/212561316-8bc61acf-ed7f-42b7-9f36-39070ff4b25b.jpg)
