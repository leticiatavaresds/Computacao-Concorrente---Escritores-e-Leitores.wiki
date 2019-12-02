# Relatório Programa Principal - Escritoras e Leitoras

## Descrição do Problema

O problema dado de Leitras e Escritoras é caracterizado pela necessidade de threads de dois tipos, leitoras e escritoras, compartilharem um mesmo recurso, que nesse caso é uma única váriável correspondente ao número de identificação da thread que a escreveu.
A execução deve seguir três regras: 
- Qualquer número de leitores pode ler do recurso compartilhado simultaneamente, mas apenas um escritor escrever por vez. 
- Quando uma escritora está escrevendo, nenhuma outra thread pode ter acesso a variável compartilhada. 
- Uma escritora não pode escrever se houver algum leitor lendo no momento. Da mesma forma, um leitor não pode ler se existe um escritor escrevendo. 

A proposta do trabalho era implemetar um programa usando a biblioteca pthread, podendo ser na linguam c ou java, que conseguisse atender as exigências acima, além de garantir a inanição (Starvation) de threads. 


## Solução Implementada

Para conseguir executar com êxito, foi tilizado nesse trabalho dois mecanismos de sincronixação dados em sala de aula:
- Mutex (pthread_mutex_t) - Bloqueia o acesso à variáveis ​​por outros threads.
- Variáveis ​​de condição - (pthread_cond_t): permite que os threads suspendam a execução e abandonem o processador até que alguma condição seja verdadeira.

### Função leitura
``` c
while (a<NLEI) {
		usleep(1);
		leit[j]=comeca_leitura(i);
		termina_leitura(i);
		a++;
		j++;
	}
```
A função leitura implementada pelas threads leitoras é dada em duas partes. 

Na primeira, a thread utiliza o mutex ao entrar na função e ao chegar na sessão critíca, verifica se as condições necessárias para que ela leia estão sendo atendidas, se não, fica bloqueada pela variável de condição até que uma escritora termine uma escrita e libere o sinal que pode permitir que ela prossiga. Ao ser bloqueada, a thread entra na fila de leitoras, estrutura implementada pela variável `l_esp` que indica quantas leitoras estão esperando para ler. Ao receber o sinal emitido por uma escritora, a leitora confere se as condições estão sendo atendidas antes de sair, caso não esteja, caso que pode ocorrer já que uma outra thread pode ter sido mais rápida, a thread volta pra fila.

Caso as condições estejam sendo satisfeitas, a leitora sai da fila e decrementa a variável `l_esp`. Começa assim a leitura, onde a thread lê o valor da variável compartilhada e escreve em um arquivo que leva o nome de sua id (variável de identificação da thread), encerrando assim a primeira parte da leitura. A parte do código descrita pode ser vista abaixo, as partes de escrita no arquivo log foram tiradas para uma melhor compreensão.

``` c
    int comeca_leitura(int i) {

	int leitura;
	pthread_mutex_lock(&mutex);
	nlida++;

	//Se houver alguma escritora escrevendo ou uma ou mais escritoras escrevendo, vai pra fila de leitoras
	if (e_cont == 1 || e_esp > 0) {
		// incrementa o número de leitoras esperando
		l_esp++;
		// fica na fila até receber o sinal de que pode ler
		while (1) {
			pthread_cond_wait(&podeler, &mutex);
			if (e_cont == 0) break;
		}
		l_esp--;
	}

	
	fprintf(arq, "\n%d",var);
	l_cont++;
	leitura = var;
	pthread_mutex_unlock(&mutex);
	return leitura;
};
```
Na segunda parte, a thread leitora encerra sua leitura chamando a função "termina_leitura", sendo essa parte de grande importância para a garantia de ausência de inanição, já que a ideia implantada foi a de uma thread de um tipo dar prioridade para threads de outro tipo. Sendo assim, quando uma thread leitora termina sua leitura, ela informa que não está mais lendo, decrementando a variável 'l_cont', e manda sinal APENAS para as escritoras.

O código pode ser visto abaixo:
```c
void termina_leitura(int i)
{
	pthread_mutex_lock(&mutex);

	//Informa qe parou de ler (--l_cont)
	//Se não houver mais leitoras lendo, libera as escritoras
	if (--l_cont == 0){
		pthread_cond_signal(&pode_escr);
	}
	pthread_mutex_unlock(&mutex);
};
```
## Função Escrita

Igual a função leitura, a função escrita implementada pelas threads escritoras também é dada em duas partes. Sendo o processo de escrita muito parecido com o de leitura.

Na primeira, a thread utiliza o mutex ao entrar na função e ao chegar na sessão critíca, verifica se as condições necessárias para que ela leia estão sendo atendidas, se não, fica bloqueada pela variável de condição até que uma leitora termine de ler ou uma escritora termine de escrever e libere o sinal que pode permitir que ela prossiga. Ao ser bloqueada, a thread entra na fila de escritoras, estrutura implementada pela variável `e_esp` que indica quantas escritoras estão esperando para ler. Ao receber o sinal, a escritora confere se as condições estão sendo atendidas antes de sair, caso não esteja, a thread volta pra fila.

Caso as condições estejam sendo satisfeitas, a escritora sai da fila, incrementa a variável `e_cont` indicando que tem uma escritora escrevendo e realiza a escrita, atribuindo o valor da sua id (variável de identificação da thread) à variável compartilhada, encerrando assim a primeira parte da escrita. A parte do código descrita pode ser vista abaixo, as partes de escrita no arquivo log foram tiradas para uma melhor compreensão.

``` c
void comeca_escrita(int i)
{
	// a escritora mais rápida será dona da sessão crítica
	pthread_mutex_lock(&mutex);
	nescrita++;
	//se tiver outra escritoras escrevendo ou uma ou mais leitora lendo,  ela espera até receber o sinal
	if (e_cont == 1 || l_cont > 0) {
		++e_esp;
		while(1){
			pthread_cond_wait(&pode_escr, &mutex);
			if (e_cont == 0 && l_cont == 0) break;

		}
		--e_esp;
	}
	//Foi liberada, pode escrever
	//Informa que tem uma escritora escrevendo:
	e_cont = 1;
	var = i;
	pthread_mutex_unlock(&mutex);
};
```

Na segunda parte, a thread escritora encerra sua leitura chamando a função "para_escrita", sendo novamente essa parte de grande importância para a garantia de ausência de inanição, já que aqui também segue a ideia de prioridade para a thread do outro tipo. A thread escritora quando termina sua escrita,  informa que não está mais lendo, decrementando a variável 'e_cont', e manda sinal APENAS para as leitoras (broadcast nesse caso, já que mais de uma leitora pode ler simultâneamente). Somente no caso da fila de leitoras estar vazia, a thread escritora manda um sinal pra liberar uma escritora.

```c
void para_escrita(int i)
{
	pthread_mutex_lock(&mutex);
	//Informa que não tem mais thread escreved
	e_cont = 0;
	//se tem leitores esperando, elas são liberadas, se não, as escritoras são liberadas
	if (l_esp > 0){
		pthread_cond_broadcast(&podeler);
	}
		//pthread_cond_signal(&podeler);
	else{
		pthread_cond_signal(&pode_escr);
	}

	pthread_mutex_unlock(&mutex);
};
```




