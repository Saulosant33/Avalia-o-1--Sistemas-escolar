import java.util.Scanner;
import java.text.DecimalFormat;

public class CalculadoraMediaEscolar {

    public static void main(String[] args) {
        // Objeto Scanner para receber a entrada do usuário
        Scanner scanner = new Scanner(System.in);
        
        // Objeto para formatar as médias com duas casas decimais
        DecimalFormat df = new DecimalFormat("0.00");

        // Array para armazenar as 8 notas anuais (N1, N2, N3, N4, N5, N6, N7, N8)
        double[] notas = new double[8];
        
        System.out.println("=========================================");
        System.out.println("   Sistema de Cálculo de Média Escolar   ");
        System.out.println("=========================================");

        // 1. Receber as 8 notas do aluno
        for (int i = 0; i < 8; i++) {
            System.out.print("Digite a nota anual #" + (i + 1) + ": ");
            // Loop para garantir que a nota digitada seja um número válido
            while (!scanner.hasNextDouble()) {
                System.out.println("Entrada inválida. Por favor, digite um número.");
                scanner.next(); // Limpa a entrada inválida
                System.out.print("Digite a nota anual #" + (i + 1) + ": ");
            }
            notas[i] = scanner.nextDouble();
        }

        // ===========================================
        // 2. Cálculo das Médias Bimestrais
        // ===========================================
        
        // As 8 notas são divididas em 4 bimestres (2 notas por bimestre)
        double mediaBim1 = (notas[0] + notas[1]) / 2.0;
        double mediaBim2 = (notas[2] + notas[3]) / 2.0;
        double mediaBim3 = (notas[4] + notas[5]) / 2.0;
        double mediaBim4 = (notas[6] + notas[7]) / 2.0;

        // ===========================================
        // 3. Cálculo das Médias Semestrais
        // ===========================================

        // O ano tem 2 semestres (4 notas ou 2 bimestres por semestre)
        // Média Semestral 1 (Bim 1 + Bim 2)
        double mediaSem1 = (mediaBim1 + mediaBim2) / 2.0; 
        
        // Média Semestral 2 (Bim 3 + Bim 4)
        double mediaSem2 = (mediaBim3 + mediaBim4) / 2.0;
        
        // Alternativamente, poderíamos usar as 4 notas:
        // double mediaSem1 = (notas[0] + notas[1] + notas[2] + notas[3]) / 4.0;
        // double mediaSem2 = (notas[4] + notas[5] + notas[6] + notas[7]) / 4.0;


        // ===========================================
        // 4. Cálculo da Média Final
        // ===========================================

        // A Média Final é a média das 8 notas anuais (ou a média dos 4 bimestres, ou a média dos 2 semestres)
        double somaNotasAnuais = 0;
        for (double nota : notas) {
            somaNotasAnuais += nota;
        }
        double mediaFinal = somaNotasAnuais / 8.0;
        
        // Equivalente: 
        // double mediaFinal = (mediaBim1 + mediaBim2 + mediaBim3 + mediaBim4) / 4.0;
        // double mediaFinal = (mediaSem1 + mediaSem2) / 2.0;

        // ===========================================
        // 5. Apresentação dos Resultados
        // ===========================================
        
        System.out.println("\n=========================================");
        System.out.println("             RESULTADOS DO ALUNO           ");
        System.out.println("=========================================");
        
        // Notas Inseridas
        System.out.println("\n--- Notas Anuais ---");
        System.out.println("Bimestre 1: " + df.format(notas[0]) + " | " + df.format(notas[1]));
        System.out.println("Bimestre 2: " + df.format(notas[2]) + " | " + df.format(notas[3]));
        System.out.println("Bimestre 3: " + df.format(notas[4]) + " | " + df.format(notas[5]));
        System.out.println("Bimestre 4: " + df.format(notas[6]) + " | " + df.format(notas[7]));


        // Médias Bimestrais
        System.out.println("\n--- Médias Bimestrais ---");
        System.out.println("Média 1º Bimestre: " + df.format(mediaBim1));
        System.out.println("Média 2º Bimestre: " + df.format(mediaBim2));
        System.out.println("Média 3º Bimestre: " + df.format(mediaBim3));
        System.out.println("Média 4º Bimestre: " + df.format(mediaBim4));

        // Médias Semestrais
        System.out.println("\n--- Médias Semestrais ---");
        System.out.println("Média 1º Semestre: " + df.format(mediaSem1));
        System.out.println("Média 2º Semestre: " + df.format(mediaSem2));
        
        // Média Final
        System.out.println("\n--- Média Final Anual ---");
        System.out.println("MÉDIA FINAL: " + df.format(mediaFinal));

        // Determinar Situação (Exemplo: Aprovado >= 7.0)
        String situacao = (mediaFinal >= 7.0) ? "APROVADO(A)" : (mediaFinal >= 5.0 ? "EM RECUPERAÇÃO" : "REPROVADO(A)");
        System.out.println("Situação Final: " + situacao);

        System.out.println("=========================================");

        // Fechar o Scanner
        scanner.close();
    }
}
