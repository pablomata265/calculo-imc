# calculo-imc
package Imc;

import java.util.Scanner;

public class CalculoImc {
    public static void main(String[] args) {
        String nome;
        double peso;
        double altura;

       Scanner scanner = new Scanner(System.in);

        System.out.println("Olá, digite seu nome: ");
        nome = scanner.nextLine();
        System.out.println("Digite seu peso: ");
        peso = scanner.nextDouble();
        System.out.println("Digite sua altura: ");
        altura = scanner.nextDouble();

        double imc = peso / (altura*altura);

        System.out.println(nome + ", seu IMC é " + String.format("%.2f", imc));

                if(imc<18.5){
                    System.out.println("Você está baixo do peso");
        } else if (imc<25) {
                    System.out.println("Seu peso está normal");
                }else if(imc<30){
                    System.out.println("Você está com sobrepeso");
                }else{
                    System.out.println("Você está com obesidade");
                }

                scanner.close();



        }
    }
