# CalculadoraApp
Projeto de uma calculadora simples e executável no terminal

import java.util.Scanner;

public class Main {
    public void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.println("Digite o primeiro numero: ");
        double num1 = sc.nextDouble();
        System.out.println("Digite o segundo numero: ");
        double num2 = sc.nextDouble();

        System.out.println("Escolha a operação (+, -, *, /");
        char operacao = sc.next().charAt(0);

        double resultado;

        switch (operacao) {

         case '+':
             resultado = num1 + num2;
             System.out.println("Resultado: " + resultado);
             break;
             case '-':
                 resultado = num1 - num2;
                 System.out.println("Resultado: " + resultado);
                 break;
                 case '*':
                     resultado = num1 * num2;
                     System.out.println("Resultado: " + resultado);
                     break;
                     case '/':
                         if (num2 != 0) {
                         resultado = num1 / num2;
                         System.out.println("Resultado: " + resultado);
                         } else {
                             System.out.println("Erro: divisão por zero");
                         }
                         break;

                         default:
                             System.out.println("Operação invalida");
        }

        sc.close();

    }

}
