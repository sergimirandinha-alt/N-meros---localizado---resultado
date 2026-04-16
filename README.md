# N-meros---localizado---resultado



	public static void main(String[] args) {
	Scanner teclado = new Scanner (System.in);
	
	String[] numeros = new String [10];
	for (int i = 0; i < numeros.length; i++) {
		System.out.println("Informe um numero: ");
		numeros[i] = teclado.nextLine();
	} 
	System.out.println("Digite um novo número para buscar: ");
	String busca = teclado.next();
	
	boolean achei = false;
	for (int i = 0; i < numeros.length; i++) {
		if (numeros[i].equals(busca)) {
			achei = true;
		}
	}
	
	if (achei) {
		System.out.println("ACHEI");
	}else {
		System.out.println("NÃO ACHEI");
	}
	
	teclado.close();
	}
