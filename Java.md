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

# Calender   

* 두 수를 입력받고 합을 구하기   
```java
import java.util.Scanner;

public class Sum {
	public static void main(String[] args) {
		System.out.println("두 수를 입력하세요.");
		Scanner scanner = new Scanner(System.in);
		String number = scanner.nextLine();
		String[] two = number.split(" ");
		int first = Integer.parseInt(two[0]);
		int second = Integer.parseInt(two[1]);
		System.out.println("두 수의 합은 " + (first + second) + "입니다.");
		
		scanner.close(); //파일 열면 꼭 닫아주어야 함
	}
}
```
```java
public static void main(String[] args) { 
	int a, b;
	Scanner scanner = new Scanner(System.in) //키보드 입력을 받음
	String s1, s2;
	s1 = scanner.next(); //String 변수로 값을 줌
	s2 = scanner.next();
	
	a = Integer.parseInt(s1);
	b = Integer.parseInt(s2);
	
	1. int c = a + b;
	System.out.println("두 수의 합은" + c + "입니다.");
	
	or
	
	2. System.out.println("두 수의 합은" + (a + b) + "입니다.");
	
	3. System.out.printf("두 수의 합은 %d입니다",a + b);
	
	4. System.out.printf("%d와 %d의 합은 %d입니다" a, b, a + b);

	Scanner.close();
}
```

* Calendar 만들기   
1. 
```java
import java.util.Scanner;
//import java.util.Arrays;

public class Calender {
	
	public void printCalender(int year, int month, int weekday) {
		System.out.printf("   <<%4d년%3d월>>\n",year, month); //%3d = 3칸 차지
		System.out.println(" SU MO TU WE TH FR SA");
		System.out.println("---------------------");
		//print blank space
		for(int i = 0 ; i < weekday; i++) {
			System.out.print("   ");
		}
		
		//윤년 실행 불가 -> if문으로 구현
		int maxDay = GetmaxDaysofmonth(year, month);
		int count = 7 - weekday;
		// int delim = (count < 7 ) ? count : 0 ;
		
		for(int i = 1 ; i <= count ; i++) { //print first line
			System.out.printf("%3d", i);
		}

		System.out.println();
		//print from second line to last

		for(int i = count + 1; i <= maxDay ; i++) {
			System.out.printf("%3d",i);
			if(i % 7 == 7 - count) { 
				// int delim = (count < 7 ) ? count : 0 ; 해서 i % 7 = delim 하면 됨
				System.out.println();
			}
		}
		System.out.println();
		System.out.println();//줄바꿈
//		System.out.println("  1  2  3  4  5  6  7");
//		System.out.println("  8  9 10 11 12 13 14");
//		System.out.println(" 15 16 17 18 19 20 21");
//		System.out.println(" 22 23 24 25 26 27 28");
	}
	
	
//	public static void main(String[] args) {
//		//cal.printsampleCalender();
//		
//		//숫자를 입력받아 해당하는 달의 최대 일수를 출력하는 프로그램
//		/* System.out.println("달을 입력하세요.");
//		Scanner scanner = new Scanner(System.in);
//		String s1 = scanner.next();
//		String[] b = {"1", "3", "5", "7", "8", "10", "12"};
//		int a = Integer.parseInt(s1);
//		
//		if(a == 2) {
//			System.out.printf("%d월은 28일까지 있습니다.", a);
//		} else if( Arrays.asList(b).contains(s1) == true  ) {
//			System.out.printf("%d월은 31일까지 있습니다.", a);
//		}
//		else {
//			System.out.printf("%d월은 30일까지 있습니다.", a);
//		} */
//		
//		
//		Scanner scanner = new Scanner(System.in);
//		System.out.println("달을 입력하세요.");
//		int month = scanner.nextInt();
//		Calender cal = new Calender(); //calender에 있는 함수 불러오기
//		//int[] maxDays = {31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
//		
//		System.out.printf("%d일은 %d일까지 있습니다. \n", month, cal.GetmaxDaysofmonth(year,month));
//		scanner.close();
//		
//	}
	private static final int[] MAX_DAYS = {31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
	private static final int[] LEAP_MAX_DAYS = {31, 29, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
	
	public static boolean isLeapYear(int year) {
		if(year % 4 == 0 && (year % 100 !=0 || year % 400 == 0)) {
			return true;
		} else {
		return false;} //boolean에서는 return 필수 없으면 에러
	}
	
	public static int GetmaxDaysofmonth(int year, int month) {
		if(isLeapYear(year)) {
			return LEAP_MAX_DAYS[month - 1];
		} else {
		return MAX_DAYS[month - 1];}
		
		/*or
		 * if (month == 1) {
		 * return 31;}
		 * else if ****
		 * 
		 * 
		 * or
		 * switch(month) {
		 * case 2:
		 * return 28;
		 * ****
		 * default:
		 * return 31;
		 * }
		 */
		
	}
}
```
```java
mport java.util.Scanner;
//쉽게 생각해기해기해
public class Calender2 {
	/* public static void main(String[] args) {
		String PROMPT="cal>";
		//System.out.println("반복횟수를 입력하세요.");
		Scanner scanner = new Scanner(System.in);
		//int repeat = scanner.nextInt();
		Calender cal = new Calender();
		
		//횟수 모르면 for, 횟수 정확하면 while이 좋음
		for (int i = 0; i < repeat; i++) {
			System.out.println("월을 입력하세요.");
			int month = scanner.nextInt();
			System.out.printf("%d월은 %d일까지 있습니다.\n", month, GetMaxDaysofMonth(month));
		} 
		
		int month = 1;
		while(true ) { //무한루프
			System.out.println("월을 입력하세요.");
			System.out.print(PROMPT);
			month = scanner.nextInt();
			if(month == -1) {
				break; //break = 루프를 빠져나가라
			}
			if(month > 12) {
				continue; //continue = 루프의 처음으로 돌아가라
			}
			System.out.printf("%d월은 %d일까지 있습니다.\n", month, cal.GetmaxDaysofmonth(month));
		}
		
		scanner.close();
	}*/
	
	private static final int[] MAX_DAYS = {31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
	
	public static int GetmaxDaysofmonth(int month) {
		return MAX_DAYS[month + 1];
	}
}
```