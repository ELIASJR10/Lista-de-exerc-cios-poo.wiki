class Numeros{
public static void main (String []args){
int x = 0, par=0, impar=0;
int i, mp, si, totalPar;
for(i=0; i<30; i++){
if(i%2==0){
	if(i>2){
	par = par*i;
	}
	else{
	par = i;
	}
}
else{
impar = impar+i; 
}
}
            System.out.println ("Soma dos ímpares é: "+impar);
            System.out.println ("Multiplicação dos pares é: "+par);
}
}
