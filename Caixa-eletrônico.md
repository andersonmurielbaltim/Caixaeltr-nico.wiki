include <stdio.h>



int main() {
    float saldo = 1000.0;
    int opcao;

    printf("Bem-vindo ao Caixa Eletronico!\n");

    while (1) {
        printf("\nOpcoes disponiveis:\n");
        printf("1. Ver saldo\n");
        printf("2. Sacar dinheiro\n");
        printf("3. Depositar dinheiro\n");
        printf("4. Sair\n");
        printf("Escolha uma opcao: ");
        scanf("%d", &opcao);

        switch (opcao) {
            case 1:
                printf("Saldo atual: R$%.2f\n", saldo);
                break;
            case 2:
                {
                    float saque;
                    printf("Digite o valor a ser sacado: R$");
                    scanf("%f", &saque);
                    if (saque <= saldo && saque > 0) {
                        saldo -= saque;
                        printf("Saque de R$%.2f realizado com sucesso.\n", saldo);
                        } else {
                        printf("Saldo insuficiente ou valor invalido.\n");
                    }
                }
                break;

             case 3:
             {
                    float deposito;
                    printf("Digite o valor a ser depositado: R$");
                    scanf("%f", &deposito);
                    if (deposito > 0) {
                        saldo += deposito;
                        printf("Deposito de R$%.2f realizado com sucesso.\n");
                    }
                 else{
                    printf("Valor de deposito invalido.\n");
                 }

                 }
                break;
            case 4:
                  printf("Saindo do Caixa Eletronico. Obrigado por usar nossos terminais");
                  return 0;
            default:
                printf("Opcao invalida. Por favor, escolha uma opcao valida.");



        }






    }














return 0;




}

