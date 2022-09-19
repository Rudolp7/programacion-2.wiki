class Persona{
Private String nombre;
Private Int edad;

Public Persona(String nombre,int edad){
   this.nombre=nombre,
   this.edad=edad;
}
public String getNombre(){
           getNombre;
          return nombre;
}
public int getEdad(){
           getEdad; 

       return edad;
  }

}

Class Cliente extends Persona{
super.Persona(nombre,edad);
Private int dinero;
Private int rfc;

Public Cliente(int dinero,int rfc){
   getDinero;
    getRfc;
  }

}

Class Trabajador extends Persona{
   super.Persona();
   Private int Sueldo;
   Private int num-Trabajador;

Public Trabajador(int datosTrabajador){
        this.sueldo;
        num-Trabajador=0001;
        getSueldo;
        getNum-Tabajador;
    }
}

Class Asesor extends Trabajador{
super.Trabajador();
Private int Area;

Public Asesor(int Area){
this.area=area;
getArea;
return Area;
}
}

Class Gerente extends Trabajador{
 super.Trabajador;
private Int sucursal;

Public Asesor(int sucursal){
  this.sucursal=sucursal;
  getsucursal;
  return sucursal;
}
}

Class Principal{
  public static void main(String arg[]){
    Cliente cliente1=new Cliente("feliche",50,1.0,"sinrfc",0]; 
     system.out.println(cliente1.getNombre());
