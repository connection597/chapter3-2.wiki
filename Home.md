* 문자형 변수에 숫자를 저장
* char 은 문자 자료형이며 음수를 저장할수 없다.
package three;

public class CharachterEx3 {

	public static void main(String[] args) {
		int a = 65;
		int b =-66;
		
		
		char a2 = 65;
//		char b2 = -66;  문자형 변수에 음수를 넣으면 오류가 발생하므로 주석 처리
		
		System.out.println((char)a);
		System.out.println((char)b);
		System.out.println(a2);
        

	}

}
