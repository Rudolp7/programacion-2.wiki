class Principal{
    public static void main(String arg[]){


    }
}

class Persona{

    private String nombre;
    private int edad;

    public Persona(String nombre,int edad){
        this.nombre=nombre;
        this.edad=edad;
    }

    public String getnombre(){
        return nombre;
    }

    public int getedad(){
        return edad;
    }
}

class Cliente extends Persona{
    super.Persona(nombre,edad);
    private int Dinero;
    private int RFC;

    public Cliente(int Dinero,int RFC){
        this.Dinero=Dinero;
        this.RFC=RFC;
    }

    public int getdinero(){
        return Dinero;
    }
    public int getrfc(){
        return RFC;
    }

}

class Trabajador extends Persona{
    super.Persona(nombre,edad);
    private int sueldo;
    private int numTrabajador;
    public Trabajador(int sueldo,int numTrabajador){
        this.sueldo=sueldo;
        this.numTrabajador=numTranajador;
    }
    public int getsueldo(){
        return sueldo;
    }
    public int getnumTrabajador(){
        return numTrabajador;
    }
}

class Asesor extends Trabajador{
    super.Trabajador(sueldo,numTrabajador);
    private int Area;

    public Asesor(int Area){
        this.Area=Area;

    }
    public int getArea(){
        return Area;
    }
}

class Gerente extends Trabajador{
    super.Trabajador(sueldo,numTrabajador);
    
    private int sucursal;

    public Gerente(int sucursal){
        this.sucursal=sucursal;
    }

    public int getSucursal(){
        return sucursal;
    }
}

