// ativiade 1
import java.util.Scanner;

public class SistemaEscolar {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        double[] notas = new double[8];
        double[] mediasBimestrais = new double[4];
        double[] mediasSemestrais = new double[2];
        double mediaFinal;

        System.out.println("=== Sistema Escolar - Cálculo de Médias ===");
        System.out.println("Digite as 8 notas anuais (duas por bimestre):");

        // Entrada das 8 notas
        for (int i = 0; i < 8; i++) {
            System.out.print("Nota " + (i + 1) + ": ");
            notas[i] = input.nextDouble();
        }

        // Cálculo das médias bimestrais (2 notas por bimestre)
        for (int i = 0; i < 4; i++) {
            mediasBimestrais[i] = (notas[i * 2] + notas[i * 2 + 1]) / 2.0;
        }

        // Cálculo das médias semestrais
        mediasSemestrais[0] = (mediasBimestrais[0] + mediasBimestrais[1]) / 2.0;
        mediasSemestrais[1] = (mediasBimestrais[2] + mediasBimestrais[3]) / 2.0;

        // Cálculo da média final
        mediaFinal = (mediasSemestrais[0] + mediasSemestrais[1]) / 2.0;

        // Exibição dos resultados
        System.out.println("\n===== Resultados =====");
        System.out.println("Práticas");
        System.out.printf("1º Bimestre: %.1f%n", mediasBimestrais[0]);
        System.out.printf("2º Bimestre: %.1f%n", mediasBimestrais[1]);
        System.out.printf("1º Semestre: %.1f%n", mediasSemestrais[0]);
        System.out.println("----------------------");
        System.out.printf("3º Bimestre: %.1f%n", mediasBimestrais[2]);
        System.out.printf("4º Bimestre: %.1f%n", mediasBimestrais[3]);
        System.out.printf("2º Semestre: %.1f%n", mediasSemestrais[1]);
        System.out.println("----------------------");
        System.out.printf("Média Final: %.1f%n", mediaFinal);

        input.close();
    }
}
// atividade 2
import java.util.Scanner;

public class ConversorTemperatura {

    public static void main(String[] args) {
        // 1. Solicitar a temperatura em Celsius ao usuário
        Scanner scanner = new Scanner(System.in);
        System.out.print("Digite a temperatura em graus Celsius (°C): ");
        double celsius = scanner.nextDouble();

        // 2. Realizar a conversão para Fahrenheit e Kelvin
        // Fórmula: °F = (°C × 9/5) + 32
        double fahrenheit = (celsius * 9/5) + 32;
        // Fórmula: K = °C + 273.15
        double kelvin = celsius + 273.15;

        // 3. Exibir os resultados
        System.out.println("\n--- Conversão de Temperatura ---");
        System.out.println("Temperatura em Celsius: " + celsius + " °C");
        System.out.println("Temperatura em Fahrenheit: " + fahrenheit + " °F");
        System.out.println("Temperatura em Kelvin: " + kelvin + " K");

        scanner.close();
    }
