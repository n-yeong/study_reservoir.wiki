> 인프런 정리   
**class명은 대문자, method는 소문자로 제목 시작해야함!**
# Hello world
```java
public class helloworld {
	public static void main(String[] args) {
		System.out.println("Hello world");
		System.out.println("Hi world");
	}
}
```

# GuGudan   
* 1. 기본
```java
public class gugudan {
	public static void main(String[] args) {
		//2단
		System.out.println("2단");
		System.out.println(2 * 1);
		System.out.println(2 * 2);
		System.out.println(2 * 3);
		System.out.println(2 * 4);
		System.out.println(2 * 5);
		System.out.println(2 * 6);
		System.out.println(2 * 7);
		System.out.println(2 * 8);
		System.out.println(2 * 9);
		
		/3단
		System.out.println("3단");
		System.out.println(3 * 1);
		System.out.println(3 * 2);
		System.out.println(3 * 3);
		System.out.println(3 * 4);
		System.out.println(3 * 5);
		System.out.println(3 * 6);
		System.out.println(3 * 7);
		System.out.println(3 * 8);
		System.out.println(3 * 9);
                }
}
```
* 2. int result (변수 정의)
```java		
		//4단
		System.out.println("4단");
		int result = 4 * 1;
		//int = 숫자 값만 정할 수 있음
		System.out.println(result);
		result = 4 * 2;
		System.out.println(result);
		result = 4 * 3;
		System.out.println(result);
		result = 4 * 4;
		System.out.println(result);
		result = 4 * 5;
		System.out.println(result);
		result = 4 * 6;
		System.out.println(result);
		result = 4 * 7;
		System.out.println(result);
		result = 4 * 8;
		System.out.println(result);
		result = 4 * 9;
		System.out.println(result); 
```
* 3. 사용자에게 값을 받기
```java
import java.util.Scanner;  //jdk 기본 도구인 기능 출력 - Scanner 사용
		System.out.println("구구단 중 출력할 단은? : ");

		Scanner scanner = new Scanner(System.in);
		int number = scanner.nextInt();

		System.out.println(number * 1);
		System.out.println(number * 2);
		System.out.println(number * 3);
		System.out.println(number * 4);
		System.out.println(number * 5);
		System.out.println(number * 6);
		System.out.println(number * 7);
		System.out.println(number * 8);
		System.out.println(number * 9); 
```
* 4. 반복문 이용
```java
		//while 반복문(6단)
		int i = 1;
		while (i < 10) {
			System.out.println(6 * i);
			i = i + 1; // i++
		}
		
		//for 반복문(7단)
		for(int j = 1; j < 10; j++){
				System.out.println(7 * j);
		}
```
		
* 5. 사용자가 입력한 값으로 출력 (if 문 사용)
```java
		//사용자가 입력한 값 출력하기
		System.out.println("구구단 중 출력할 값은?");
		Scanner scanner = new Scanner(System.in);
		int number = scanner.nextInt();
		System.out.println("사용자가 입력한 값 : " + number);
		
		if(number < 2) {
			System.out.println("잘못 입력했습니다.");	
		} else if(number > 9) {
			System.out.println("잘못 입력했습니다.");	
		}
		else {
			for(int i = 1; i < 10; i++) {
				System.out.println(number * i);
			}
		} 
```
* 6. 배열 이용
```java
		
		//배열
		int[] result = new int[9]; //data가 9개의 정수만 넣어질 수 있는 배열
		for(int i = 0; i < result.length; i++) {
			result[i] = 2 * (i + 1);
		}
		
		for(int i = 0; i < result.length;i++) {
			System.out.println(result[i]);
		}
		
		result = new int[9]; //기존 배열에 덮어씌우기
		for(int i = 0; i < result.length; i++) {
			result[i] = 3 * (i + 1);
		}
		
		for(int i = 0; i < result.length;i++) {
			System.out.println(result[i]);
		}
		
		int[] times = new int[9]; //새로운 배열 생성
		for(int i = 0; i < result.length; i++) {
			result[i] = 4 * (i + 1);
		}
		
		for(int i = 0; i < result.length;i++) {
			System.out.println(result[i]);
		} 
		
		//2중 for문으로 중복 제거
		int[] result = new int[9];
		for(int i = 0; i < result.length; i++) {
			for(int j = 1; j <= result.length; j++) {
				result[i] = (i + 1)  * j;
				System.out.println(result[i]);
			}
		} 
```
* 7. method 이용해서 중복 제거
```java
		//메소드 이용해서 중복 제거
* * *
//main class 분리
public class gugudanmain {
	public static void main(String[] args) {
		for(int i = 2; i < 10; i++) {
			int[] result = gugudan.calculate(i); //class명 적어주어야 가져옴
			gugudan.print(result);
		}
	}
}
* * *
		for(int i = 2; i < 10; i++) {
			int[] result = calculate(i);
			print(result);
		}
	} 
	
	public static int[] calculate(int times) { //정수 배열의 변수와 같도록 (void 위치)
		int[] result = new int[9];
		for(int i = 0; i < result.length; i++) {
			result[i] = times * (i + 1);
		}
		return result;
	}
	
	public static void print(int[] result) {
		for(int i = 0; i < result.length;i++) {
			System.out.println(result[i]);
		}
	}
```

+) 예제
```java
	//88단 1919단 만들기
	public static void main(String[] args) {
		System.out.println("구구단에서 출력할 단은? : ");
		Scanner scanner = new Scanner(System.in);
		int number = scanner.nextInt();
		for(int i = 2; i <= number; i++) {
			for(int j = 1; j <= number; j++) {
				System.out.println(i * j);
			}		
		}
	} */
	
	
	
	//사용자가 숫자 2개를 문자열로 입력하고 , 기준으로 나눈 후 곱하기 만들기
	public static void main(String[] args) {
		System.out.println("숫자 2개를 입력하세요");
		Scanner scanner = new Scanner(System.in);
		String inputValue = scanner.nextLine();
		
		String[] splitedValue = inputValue.split(","); //,기준으로 분리
		int first = Integer.parseInt(splitedValue[0]);
		int second = Integer.parseInt(splitedValue[1]);
		
		for(int i = 2; i <= first; i++) {
			for(int j =1; j <= second; j++) {
				System.out.println(i * j);
			}
		}
```

# 