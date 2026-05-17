package sistemagestionestudiantes;
import java.util.ArrayList;
import java.util.Scanner;

/**
 *
 * @author pardo y migue
 * Se define el cómo se representa el modelo de datos de un Estudiante.
 */
class Estudiante {
    private int id;
    private String nombre;
    private int edad;

    public Estudiante(int id, String nombre, int edad) {
        this.id = id;
        this.nombre = nombre;
        this.edad = edad;
    }

public int getId() { return id; }
    public String getNombre() { return nombre; }
    public int getEdad() { return edad; }
}

public class Sistemagestionestudiantes {
    /**
     * Código reutilizable (Procedimiento).
     * Muestra información de un estudiante en un formato unificado.
     */
    public static void mostrarEstudiante(Estudiante estudiante) {
        System.out.println("  [ID: " + estudiante.getId() + "] - Nombre: " + 
                           estudiante.getNombre() + " | Edad: " + estudiante.getEdad());
    }

    
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        
        // Estructura para agregar datos (flexible)
        ArrayList<Estudiante> estudiantes = new ArrayList<>();
        
        // Variables de control especial
        int totalEstudiantes = 0;      
        boolean banderaSalir = false;  
        System.out.println("=== Sistema de Gestión de Estudiantes (SGE) ===");
                // Este será el Bucle para mantener el programa activo hasta que banderaSalir sea true
        while (!banderaSalir) {
            System.out.println("\n--- Menú Principal ---");
            System.out.println("1. Agregar estudiante");
            System.out.println("2. Mostrar todos los estudiantes");
            System.out.println("3. Buscar estudiante por ID");
            System.out.println("4. Salir");
            System.out.print("Seleccione una opción: ");
            String opcion = scanner.nextLine();
            
            // Decisión multiple enruta la acción del usuario
            
             switch (opcion) {
                
                case "1": 
                    System.out.println("\n[ Agregar Nuevo Estudiante ]");
                    try {
             // manejo robusto de entradas: Usamos "parselnt" para evitar el salto de linea residual de nextlnt()
                        System.out.println(" Ingrese el ID del estudiante (numèrico): ");
                        int id = Integer.parseInt(scanner.nextLine());
                                
                        System.out.print("Ingrese el nombre completo: ");
                        String nombre = scanner.nextLine();
                        
                        System.out.print("Ingrese la edad: ");
                        int edad = Integer.parseInt(scanner.nextLine());

                        // Se crea el objeto y se almacena en la lista
                        Estudiante nuevoEstudiante = new Estudiante(id, nombre, edad);
                        estudiantes.add(nuevoEstudiante);
totalEstudiantes++; // Incremento variable de conteo
                        System.out.println("Exito: Estudiante agregado. Total en sistema: " + totalEstudiantes);
                        
                    } catch (NumberFormatException e) {
                        // Anticipación de errores si el usuario ingresa texto en campos numéricos
                        System.out.println("Error: El ID y la Edad deben ser valores numéricos enteros. Intente nuevamente.");
                    }
                    break;

                case "2": 
                    System.out.println("\n[ Lista de Estudiantes Registrados ]");
                    // Validar si hay datos antes de intentar iterar
                    if (totalEstudiantes == 0) {
                        System.out.println("El registro está vacío en este momento.");
                    } else {
                        // Bucle iterativo para mostrar cada elemento de la colección
                        for (Estudiante est : estudiantes) {
                            mostrarEstudiante(est); // Invocación de unidad de código reutilizable
                        }
                    }
                    break;
                    case "3": 
                    System.out.println("\n[ Buscar Estudiante ]");
                        try {
                        System.out.print("Ingrese el ID del estudiante a buscar: ");
                        int idBuscar = Integer.parseInt(scanner.nextLine());
                        boolean estudianteEncontrado = false; 
                        for (Estudiante est : estudiantes) {
                            // Decisión simple: evalúa si el ID iterado coincide con el buscado
                            if (est.getId() == idBuscar) {
                                System.out.println("¡Estudiante encontrado!");
                                mostrarEstudiante(est);
                                estudianteEncontrado = true;
                                break; // Rompe el ciclo for prematuramente para ahorrar recursos
                            }
                        }
                        // Decisión simple: notifica al usuario si se recorrió la lista sin éxito
                        if (!estudianteEncontrado) {
                            System.out.println("No se encontró ningún estudiante asociado al ID: " + idBuscar);
                        }
                        
                    } catch (NumberFormatException e) {
                        System.out.println("Error: El ID de búsqueda debe ser un número entero.");
                    }
                    break;

                case"4": 
                    System.out.println("\nFinalizando ejecución. ¡Hasta pronto!");
                    banderaSalir = true; // Altera la condición del while principal, logrando una salida limpia
                    break;
                    
                default: 
                    // Manejo de opción no reconocida
                    System.out.println("\nOpción no válida. Por favor, introduzca un número del 1 al 4.");
                    break;
                    
            }
        }
        
        // Liberar recursos
        scanner.close(); 

            }
       }
