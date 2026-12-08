/* Ejemplo 2: hilos implementando la interfaz Runnable. */
public class ThreadEjemplo1 implements Runnable {
public void run() {
for (int i = 0; i < 5; i++)
System.out.println(i + " " + Thread.currentThread().getName());
System.out.println("Termina thread " + Thread.currentThread().getName());
}
public static void main(String[] args) {
ThreadEjemplo1 ejemplo = new ThreadEjemplo1();
Thread thread = new Thread(ejemplo, "Pepe");
thread.start();
ThreadEjemplo1 ejemplo1 = new ThreadEjemplo1();
Thread thread1 = new Thread(ejemplo1, "Juan");
thread1.start();
System.out.println("Termina thread main");
}
}
