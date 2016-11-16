#Chap 11. 컬렉션 프레임웍과 유용한 클래스
##유용한 클래스들
###Calendar와 Date
- 가능하면 Date보다는 Calendar를 사용하도록 하는 것이 좋다.

- 간단한 날짜처리는 Date를 사용하는 것이 낫다.

- 반드시 Date를 사용해야하는 경우도 있으므로 Calendar와 Date간의 변환방법을 알아두어야 한다.

  1. Calendar를 Date로 변환

    ```java
    Calendar cal = Calendar.getInstance();
    ...
    Date d = new Date(Cal.getTimeInMillis());
    ```
  2. Date를 Calendar로 변환

    ```java
    Date d = new Date();
    ...
    Calendar cal = Calendar.getInstance();
    cal.setTime(d);
    ```
- Calendar는 추상클래스이기 때문에 직접 객체를 생성할 수 없고, 메서드를 통해서 완전히 구현된 클래스의 인스턴스를 얻어야 한다.
- 인스턴스를 직접 생성해서 사용하지 않고 이처럼 메서드를 통해서 인스턴스를 반환받게 하는 이유는 최소한의 변경으로 프로그램이 동작할 수 있도록 하기 위한 것이다.

  ````java
import java.util.*;
class  CalendarEx1 {
	public static void main(String[] args) 
	{      // 기본적으로 현재날짜와 시간으로 설정된다.
		Calendar today = Calendar.getInstance();
        
		System.out.println("이 해의 년도 : " + today.get(Calendar.YEAR));
 	    System.out.println("월(0~11, 0:1월): " + today.get(Calendar.MONTH));
	    System.out.println("이 해의 몇 째 주: " + today.get(Calendar.WEEK_OF_YEAR));
	    System.out.println("이 달의 몇 째 주: " + today.get(Calendar.WEEK_OF_MONTH));
	    // DATE와 DAY_OF_MONTH는 같다.
	    System.out.println("이 달의 몇 일: " + today.get(Calendar.DATE));
	    System.out.println("이 달의 몇 일: " + today.get(Calendar.DAY_OF_MONTH));
	    System.out.println("이 해의 몇 일: " + today.get(Calendar.DAY_OF_YEAR));
	    System.out.println("요일(1~7, 1:일요일): " + today.get(Calendar.DAY_OF_WEEK)); // 1:일요일,2:월요일,...7:토요일
	    System.out.println("이 달의 몇 째 요일: " + today.get(Calendar.DAY_OF_WEEK_IN_MONTH));
		System.out.println("오전_오후(0:오전, 1:오후): " + today.get(Calendar.AM_PM));
		System.out.println("시간(0~11): " + today.get(Calendar.HOUR));
		System.out.println("시간(0~23): " + today.get(Calendar.HOUR_OF_DAY));
		System.out.println("분(0~59): " + today.get(Calendar.MINUTE));
		System.out.println("초(0~59): " + today.get(Calendar.SECOND));
		System.out.println("1000분의 1초(0~999): " + today.get(Calendar.MILLISECOND));
		// 천분의 1초를 시간으로 표시하기 위해 3600000으로 나누었다.(1시간 = 60 * 60초)
		System.out.println("TimeZone(-12~+12): " + (today.get(Calendar.ZONE_OFFSET)/(60*60*1000))); 
		System.out.println("이 달의 마지막 날: " + today.getActualMaximum(Calendar.DATE) ); // 이 달의 마지막 일을 찾는다.
	}
}
  ````
  실행결과
  ````java
  이 해의 년도 : 2016
월(0~11, 0:1월): 10
이 해의 몇 째 주: 47
이 달의 몇 째 주: 3
이 달의 몇 일: 15
이 달의 몇 일: 15
이 해의 몇 일: 320
요일(1~7, 1:일요일): 3
이 달의 몇 째 요일: 3
오전_오후(0:오전, 1:오후): 1
시간(0~11): 8
시간(0~23): 20
분(0~59): 10
초(0~59): 32
1000분의 1초(0~999): 147
TimeZone(-12~+12): 9
이 달의 마지막 날: 30
  ````
  * getInstance()메서드가 static인 이유는 메서드 내의 코드에서 인스턴스 변수를 사용하거나 인스턴스 메서드를 호출하지 않기 때문이다.
  * getInstance()를 통해서 얻은 인스턴스는 기본적으로 현재 시스템의 날짜와 시간에 대한 정보를 담고 있다. (원하는 날짜나 시간으로 설정하려면 set메서드를 사용)


###Random()

- Math.random()과 Random의 가장 큰 차이점은? 종자값 설정여부
- 종자값은 난수를 만드는 공식에 사용되는 값으로 같은 공식에 같은 값을 넣으면 같은 결과를 얻는 것처럼 같은 종자값을 넣으면 같은 난수를 얻게 된다.
- 각 메서드가 반환하는 값의 범위와 nextBytes()는 BigInteger(int signum, byte[] magnitude)와 함께 사용하면 int의 범위인 -2^31 ~ 2^31-1보다 넓은 범위의 난수를 얻을 수 있다.

	| 메서드                       | 설명                                                                       |
	|------------------------------|----------------------------------------------------------------------------|
	| Random()                     | System.현재시간을 종자값(seed)으로 이용하는 Random인스턴스를 생성          |
	| Random(long seed)            | 매개변수see를 종자값으로 이용하는 Random인스턴스를 생성                    |
	| boolean nextBoolean()        | boolean타입의 난수를 반환                                                  |
	| void nextBytes(byte[] bytes) | bytes배열에 bytexkdlqdml skstnfmf codnjtj qksghks                          |
	| double nextDouble()          | double타입의 난수를 반환 (0.0 <= x < 1.0)                                  |
	| float nextFloat()            | float타입의 난수를 반환 (0.0 <= x < 1.0)                                   |
	| double nextGaussian()        | 평균은 0.0이고 표준편차는 1.0인 가우시안분포에 따른 double형의 난수를 반환 |
	| int nextInt()                | int타입의 난수를 반환 (int의 전범위)                                       |
	| int nextInt(int n)           | 0 ~ n의 범위에 있는 int 값을 반환 (n은 범위에 포함되지 않음)               |
	| long nextLong()              | long타입의 난수를 반환 (long의 전범위)                                     |
	| void setSeed(long seed)      | 종자값을 주어진 값(seed)으로 변경                                          |

	````java
public Random() {
	this(System.currentTimeMillis()); //종자값을 System.currentTimeMillis()로 하기 때문에 실행할 때마다 얻는 난수가 달라짐
}
````
	````java
    class RandomEx1 {
	public static void main(String args[]) {
		Random rand = new Random(1);
		Random rand2 = new Random(1);

		System.out.println("= rand =");
		for(int i=0; i < 5; i++)
			System.out.println(i + ":" + rand.nextInt());

		System.out.println();
		System.out.println("= rand2 =");
		for(int i=0; i < 5; i++)
			System.out.println(i + ":" + rand2.nextInt());
//			System.out.println(rand2.nextInt(5));

	}
    ````
    실행결과
    ````java
= rand =
0:-1155869325
1:431529176
2:1761283695
3:1749940626
4:892128508
= rand2 =
0:-1155869325
1:431529176
2:1761283695
3:1749940626
4:892128508
    ````

###정규식
- 텍스트 데이터 중에서 원하는 조건과 일치하는 문자열을 찾아내기 위해 사용하는 것으로 미리 정의된 기호와 문자를 이용해서 작성한 문자열을 말한다. 
- 원래 Unix에서 사용하던 것이고 Perl의 강력한 기능이었는데 요즘은 Java를 비롯해 다양한 언어에서 지원하고 있다.
- 정규식을 이용하면 많은 양의 텍스트 파일 중에서 원하는 데이터를 손쉽게 뽑아낼 수 있고 입력된 데이터가 형식에 맞는지 체크할 수 있다.

	````java
	import java.util.regex.*;	// Pattern과 Matcher가 속한 패키지

	class RegularEx1
{
	public static void main(String[] args) 
	{
		String[] data = {"bat", "baby", "bonus",
				    "cA","ca", "co", "c.", "c0", "car","combat","count",
				    "date", "disc"};		
		Pattern p = Pattern.compile("c[a-z]*");	// c로 시작하는 소문자영단어 (정규식 정의)

		for(int i=0; i < data.length; i++) {
			Matcher m = p.matcher(data[i]); // 정규식(패턴)을 데이터와 비교
			if(m.matches())
				System.out.print(data[i] + ",");
		}
	}
}
````
실행결과
````java
ca,co,car,combat,count,
````

- 정규식의 일부를 괄호로 나누어 묶어서 그룹화할 수 있다.

	````java
	import java.util.regex.Matcher;
	import java.util.regex.Pattern;

	class RegularEx3
{
	public static void main(String[] args) 
	{
		String source = "HP:011-1111-1111, HOME:02-999-9999 ";
		String pattern = "(0\\d{1,2})-(\\d{3,4})-(\\d{4})";

		Pattern p = Pattern.compile(pattern);
		Matcher m = p.matcher(source);

		int i=0;
		while(m.find()) {
			System.out.println( ++i + ": " + m.group() + " -> "+ m.group(1)+", "+ m.group(2)+", "+ m.group(3));		
		}
	}
}

	````
실행결과
````java
1: 011-1111-1111 -> 011, 1111, 1111
2: 02-999-9999 -> 02, 999, 9999
````

- find()는 주어진 소스 내에서 패턴과 일치하는 부분을 찾아내면 true를 반환하고 찾지 못하면 false를 반환한다.
- find()를 호출해서 패턴과 일치하는 부분을 찾아낸 다음, 다시 find()를 호출하면 이전에 발견한 패턴과 일치하는 부분의 다음부터 다시 패턴매칭을 시작한다.

###Scanner
- 화면, 파일, 문자열과 같은 입력소스로부터 문자데이터를 읽어오는데 도움을 줄 목적으로 JDK1.5 부터 추가되었다.
- Scanner에는 다음과 같은 생성자를 지원하기 때문에 다양한 입력소스로부터 데이터를 읽을 수 있다.

	````
Scanner(String source)
Scanner(File source)
Scanner(File source, String charsetName)
Scanner(InputStrean source)
Scanner(InputStrean source, String charsetName)
Scanner(Readable source)
Scanner(ReadableByteChannel source)
Scanner(ReadableByteChannel source, String charsetName)
	````
- Scanner는 정규식 표현을 이용한 라인단위의 검색을 지원하며 구분자에도 정규식 표현을 사용할 수 있어서 복잡한 형태의 구분자도 처리가 가능하다.

	````
Scanner useDelimiter(Pattern pattern)
Scanner useDelimiter(String pattern)
	````

	````
//JDK1.5 이전
BufferedReader br = new BufferedReader(new InputStreanReader(System.in));
String input = br.readLine();

 //JDK1.5 이후
Scanner s = new Scanner(System.in);
String input = s.nextLine();
	````
- 입력받을 값이 숫자라면 nextLine()대신 nextInt() 또는 nextLong()과 같은 메서드를 사용할 수 있다.
- Scanner에서는 이와 같은 메서드를 제공함으로써 입력받은 문자를 다시 변환하는 수고를 덜어 준다.



````java
import java.util.Scanner;
import java.io.File;

class ScannerEx2 {
	public static void main(String[] args) throws Exception
	{
		Scanner sc = new Scanner(new File("data2.txt"));
		int sum = 0;
		int cnt = 0;

		while (sc.hasNextInt()) {
			sum += sc.nextInt();
			cnt++;
		}

		System.out.println("sum="+sum);
		System.out.println("average="+ (double)sum/cnt);
	}
}
````

###StringTokenizer
- 긴 문자열을 지정된 구분자를 기준으로 토큰이라는 여러 개의 작은 문자열로 잘라내는 데 사용된다.
- Ex) "100,200,300,400" → "100", "200", "300", "400" ( 구분자 : , )
- 이 외에도 String의 split(String regex)를 사용하거나 Scanner의 Scanner(String source)와 Scanner useDelimiter(String pattern)을 사용할 수 있지만 이 두 가지 방법은 정규식 표현을 사용해야하므로 정규식 표현에 익숙하지 않은 경우 StringTokenizer를 사용하는 것이 간단하면서도 명확한 결과를 얻을 수 있다.
- 그러나 StringTokenizer는 구분자로 단 하나의 문자 밖에 사용하지 못하기 때문에 보다 복잡한 형태의 구분자로 문자열을 나누어야 할 때는 Scanner와 split 메서드를 사용해야 할 것이다.
- 두 문자 이상의 구분자를 사용해야 한다면, Scanner와 String클래스의 split 메서드를 사용해야한다.

| 생성자 / 매서드    | 설명 |	
|-------------------|------|
| StringTokenizer(String str, String delim)| 문자열(str)을 지정된 구분자(delim)로 나누는 StringTokenizer를 생성(구분자는 토큰으로 간주되지 않음)|
| StringTokenizer(String str, String delim, boolean returnDelims) | 문자열(str)을 지정된 구분자(delim)로 나누는 StringTokenizer를 생성. returnDelims의 값을 true로 하면 구분자도 토큰으로 간주됨 |
| int countTokens()   | 전체 토큰의 수를 반환    |
| boolean hasMoreTokens()  | 토큰이 남아있는지 알려줌   |
| String nextToken() | 다음 토큰을 반환  |

	````java
	import java.util.*; 

	class StringTokenizerEx1 { 
      public static void main(String[] args)
      { 
			String source = "100,200,300,400";
			StringTokenizer st = new StringTokenizer(source, ",");

			while(st.hasMoreTokens()){
				System.out.println(st.nextToken());
			}
      } 
} 
	````
    실행결과

    ````java
100
200
300
400

    ````

###형식화 클래스
- java.text패키지에 포함되어 있으며 숫자, 날짜, 텍스트 데이터를 일정한 형식에 맞게 표현할 수 있는 방법을 객체지향적으로 설계하여 표준화하였다.
- 객체를 생성하고 메서드를 호출하는 과정이 다소 번거롭게 보이긴 해도 기능을 유연하게 확장할 수 있도록 설계되어 있어서 용도에 맞춰 다양하게 적용될 수 있다는 장점을 갖는다.
- 형식화 클래스는 형식화에 사용될 패턴을 정의하는데, 데이터를 정의된 패턴에 맞춰 형식화할 수 있을 뿐만 아니라 역으로 형식화된 데이터에서 원래의 데이터를 얻어낼 수도 있다. ("123"의 문자열을 Integer.parseInt()를 사용해서 숫자로 변환하는 것과 같다.)

##### DecimalFormat
- 숫자 데이터를 정수, 부동소수점, 금액등의 다양한 형식으로 형식화
- 반대로 일정한 형식의 텍스트 데이터를 숫자로 쉽게 변환하는 것도 가능

	````java
	import java.text.*;

	class DecimalFormatEx2 
{
	public static void main(String[] args) 
	{
		DecimalFormat df = new DecimalFormat("#,###.##");
		DecimalFormat df2 = new DecimalFormat("#.###E0");

		try {
			Number num = df.parse("1,234,567.89");
			System.out.print("1,234,567.89" + " -> ");

			double d = num.doubleValue(); 
			System.out.print(d + " -> ");

			System.out.println(df2.format(num));
		} catch(Exception e) {}
	} // main
}
````
출력결과
````java
1,234,567.89 → 1234567.89 → 1.235E6
````

##### SimpleDateFormat
- Date와 Calendar만으로는 날짜 데이터를 원하는 형태로 다양하게 출력하는 것은 불편하고 복잡하다.

	````java
    import java.util.*;
	import java.text.*;

	class DateFormatEx1
{
	public static void main(String[] args) 
	{
		Date today = new Date();

		SimpleDateFormat sdf1, sdf2, sdf3, sdf4;
		SimpleDateFormat sdf5, sdf6, sdf7, sdf8, sdf9;

		sdf1 = new SimpleDateFormat("yyyy-MM-dd");
		sdf2 = new SimpleDateFormat("''yy년 MMM dd일 E요일");
		sdf3 = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss.SSS");
		sdf4 = new SimpleDateFormat("yyyy-MM-dd hh:mm:ss a");

		sdf5 = new SimpleDateFormat("오늘은 올 해의 D번째 날입니다.");
		sdf6 = new SimpleDateFormat("오늘은 이 달의 d번째 날입니다.");
		sdf7 = new SimpleDateFormat("오늘은 올 해의 w번째 주입니다.");
		sdf8 = new SimpleDateFormat("오늘은 이 달의 W번째 주입니다.");
		sdf9 = new SimpleDateFormat("오늘은 이 달의 F번째 E요일입니다.");

		System.out.println(sdf1.format(today));	// format(Date d)
		System.out.println(sdf2.format(today));
		System.out.println(sdf3.format(today));
		System.out.println(sdf4.format(today));
		System.out.println();
		System.out.println(sdf5.format(today));
		System.out.println(sdf6.format(today));
		System.out.println(sdf7.format(today));
		System.out.println(sdf8.format(today));
		System.out.println(sdf9.format(today));
	}
}
    ````
    실행결과
    ````java
    2016-11-15
	'16년 11월 15일 화요일
	2016-11-15 20:50:03.332
	2016-11-15 08:50:03 오후

	오늘은 올 해의 320번째 날입니다.
	오늘은 이 달의 15번째 날입니다.
	오늘은 올 해의 47번째 주입니다.
	오늘은 이 달의 3번째 주입니다.
	오늘은 이 달의 3번째 화요일입니다.

    ````
-- 아래 예제는 Date인스턴스만 format메서드에 사용될 수 있기 때문에 Calendar인스턴스를 Date인스턴스로 변환하는 방법을 보여주는 예제임
    ````java
    import java.util.*;
	import java.text.*;

	class DateFormatEx2
	{
		public static void main(String[] args) 
		{
			// Calendar와 Date간의 변환은 다음과 같이 한다.
			Calendar cal = Calendar.getInstance();
			cal.set(2005, 9, 3);	// 2005년 10월 3일 - Month는 0~11의 범위를 갖는다.
	
			Date day = cal.getTime();

			SimpleDateFormat sdf1, sdf2, sdf3, sdf4;
			sdf1 = new SimpleDateFormat("yyyy-MM-dd");
			sdf2 = new SimpleDateFormat("yy-MM-dd E요일");
			sdf3 = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss.SSS");
			sdf4 = new SimpleDateFormat("yyyy-MM-dd hh:mm:ss a");

			System.out.println(sdf1.format(day)); // format(Date d)
			System.out.println(sdf2.format(day));
			System.out.println(sdf3.format(day));
			System.out.println(sdf4.format(day));
		}
	}
    ````
    실행결과
    ````java
2005-10-03
05-10-03 월요일
2005-10-03 20:51:18.373
2005-10-03 08:51:18 오후
    ````
##### ChoiceFormat
- 특정 범위에 속하는 값을 문자열로 변환해준다.
- 연속적 또는 불연속적인 범위의 값들을 처리하는 데 있어서 if문이나 switch문은 적절하지 못한 경우가 많기 때문에 ChoiceFormat을 잘 사용하면 복잡하게 처리될 수밖에 없었던 코드를 간단하고 직관적으로 만들 수 있다.

	````java
    import java.util.*;
	import java.text.*;

	class ChoiceFormatEx1 
	{
		public static void main(String[] args) 
		{
			double[] limits = {60, 70, 80, 90};	// 낮은 값부터 큰 값의 순서로 적어야한다.
			// limits, grades간의 순서와 개수를 맞추어야 한다. 
			String[] grades = {"D", "C", "B", "A"};	
			
			int[] scores = { 100, 95, 88, 70, 52, 60, 70};

			ChoiceFormat form = new ChoiceFormat(limits, grades);

			for(int i=0;i<scores.length;i++) {
				System.out.println(scores[i]+":"+form.format(scores[i]));		
			}
		}
	}
    ````
    실행결과
    ````java
100:A
95:A
88:B
70:C
52:D
60:D
70:C
    ````
-- limits 배열은 범위의 경계값을 저장하는데 사용되었고 grades 배열은 범위에 포함된 값을 치환할 문자열을 저장하는데 사용됨
-- 경계값은 double형으로 반드시 모두 오름차순으로 정렬되어 있어야 하며, 치환 될 문자열의 개수는 경계값에 의해 정의된 범위의 개수와 일치해야됨. 그렇지 않으면 IllegalArgumentException이 발생함

##### MessageFormat
- 데이터를 정해진 양식에 맞게 출력할 수 있도록 해준다.
- 데이터가 들어갈 자리를 마련해 놓은 양식을 미리 작성하고 프로그램을 이용해서 다수의 데이터를 같은 양식으로 출력할 때 사용하면 좋다.

	````java
    import java.util.*;
	import java.text.*;

	class MessageFormatEx1 
	{
		public static void main(String[] args) 
		{
			String msg = "Name: {0} \nTel: {1} \nAge:{2} \nBirthday:{3}. ";

			Object[] arguments = {
				"이자바","02-123-1234", "27", "07-09"
			};

			String result = MessageFormat.format(msg, arguments);
			System.out.println(result);
		}
	}
    ````
    실행결과
    ````java
Name: 이자바 
Tel: 02-123-1234 
Age:27 
Birthday:07-09. 
    ````

###제네릭스
- 다양한 타입의 객체들을 다루는 메서드나 컬렉션 클래스에 컴파일 시의 타입 체크를 해주는 기능이다.
- 객체의 타입을 컴파일 시에 체크하기 때문에 객체의 타입 안정성을 높이고 형변환의 번거로움이 줄어든다.
	````
제네릭스의 장점
-타입 안정성을 제공한다.
-타입체크와 형변환을 생략할 수 있으므로 코드가 간결해 진다.
    ````
- 다룰 객체의 타입을 미리 명시해줌으로써 형변환을 하지 않아도 되게 하는 것 !
- 참조형 타입, 간단히 말해서 '타입'을 의미하는 기호로 'T'를 사용한다. 어떠한 참조형 타입도 가능하다.
- 요소를 의미하는 'E', 키를 의미하는 'K', 값을 의미하는 'V'도 사용된다.
기호의 종류만 다를 뿐 '임의의 참조형 타입'을 의미하는 것은 모두 같다.
- 기존에는 다양한 종류의 타입을 다루는 메서드의 매개변수나 리턴타입으로 Object타입의 참조변수를 많이 사용했고, 그로 인해 형변환이 불가피했지만, 이제 Object타입 대신 원하는 타입을 지정하기만 하면 되는 것이다.

#####ArrayLiat< E>
````java
public class ArrayList extends AbstractList
		implements List, RandomAccess, Cloneable, java.io.Serializable
{
	private transient Object[] elementData;
    public boolean add(Object o) { /* 내용생략 */}
    public Object get(int index) { /* 내용생략 */}
    ...
}
````
* 위의 코드는 제네릭스가 도입되기 이전의 ArrayList의 소스이고 아래의 소스는 제네릭스가 도입된 이후의 소스이다.
* Object타입 대신 임의의 타입 'E' 가 사용된 것을 알 수 있다.

````java
public class ArrayList<E> extends AbstractList<E>
		implements List<E>, RandomAccess, Cloneable, java.io.Serializable
{
	private transient E[] elementData;
    public boolean add(E o) { /* 내용생략 */}
    public E get(int index) { /* 내용생략 */}
    ...
}
````
* 'E' 대신 어떤 다른 문자를 사용해도 상관없지만 소스코드 내에서 같은 문자를 일관되게 사용해야한다. 이는 매개변수이름을 다르게 해도 메서드 내에서만 같은 이름을 사용하면 문제없는 것과 같다.

````java
// Tv객체만 저장할 수 있는 ArrayList를 생성
ArrayList<TV> tvList = new ArrayList<TV>();
tvList.add(new Tv());
tvList.add(new Audio()); // 컴파일 에러 발생
````
저장된 객체를 꺼낼 때는 이미 어떤 타입의 객체들이 저장되어 있는지 알고 있기 때문에 형변환할 필요가 없다.
````java
// 제네릭스를 적용하지 않은 코드
ArrayList tvList = new ArrayList();
tvList.add(new Tv());
Tv t = (Tv)tvList.get(0);
````
↕
````java
// 제네릭스를 적용한 코드
ArrayList<Tv> tvList = new ArrayList<Tv>();
tvList.add(new Tv());
Tv t = tvList.get(0);
````
- 다형성을 사용해야하는 경우에는 조상타입을 지정함으로써 여러 종류의 객체를 저장할 수 있다.

````java
class Product{}
class Tv extends Prodect{}
class Audio extends Product{}

//Product클래스의 자손객체들을 저장할 수 있는 ArrayList를 생성
ArrayList<Product> list = new ArrayList<Product>();
list.add(new Product());
list.add(new Tv()); // 컴파일 에러가 발생하지 않는다.
list.add(new Audio()); // 컴파일 에러가 발생하지 않는다.

Product p = list.get(0); // 형변환이 필요없다.
Tv t = (Tv)list.get(1); // 형변환을 필요로 한다.
````
````java
public static void printAll(ArrayList<Product> list) {
	for(Unit u : list) {
    	System.out.println(u);
    }
}
public static void main(String[] args) {
	ArrayList<Prodect> productList = new ArrayList<Product> ();
    ArrayList<Tv> tvList = new ArrayList<Tv>();
    
    printAll(productList);
    printAll(tvList); // 컴파일 에러 발생!
}
````
위와 같이 메서드의 매개변수 타입이 ArrayList<Product>로 선언된 경우, 이 메서드의 매개변수로는 ArrayList<Product>타입의 객체만 사용할 수 있다.

- 컴렉션에 저장될 캑체에도 다형성이 필요할 때는 와일드 카드'?'를 사용하면 된다.
- 와일드 카드는 하나 이상의 타입을 지정하는 것을 가능하게 해준다.
	````java
    //product 또는 그 자손들이 담긴 ArrayList를 매개변수로 받는 메서드
    public static void printAll (ArrayList<? extends Product> list) {
    	for(Unit u : list) {
        	System.out.println(u);
        }
    }
    ````

##### Iterator< E>
````java
import java.util.*;

//제네릭스를 적용한 예제
class GenericsEx2
{
	public static void main(String[] args) 
	{
		ArrayList<Student> list = new ArrayList<Student>();
		list.add(new Student("자바왕",1,1));
		list.add(new Student("자바짱",1,2));
		list.add(new Student("홍길동",2,1));
		list.add(new Student("전우치",2,2));

		Iterator<Student> it = list.iterator();

		while(it.hasNext()) {
			Student s = it.next();
			System.out.println(s.name);
		}
	} // main
}

class Student {
	String name = "";
	int ban;
	int no;

	Student(String name, int ban, int no) {
		this.name = name;
		this.ban = ban;
		this.no = no;
	}
}
````
실행결과
````java
자바왕
자바짱
홍길동
전우치
````
ArrayList에 Student객체를 저장할 것이라고 지정을 했어도 Iterator타입의 참조변수를 선언할 때 저장된 객체의 타입을 지정해주지 않으면, Iterator의 next()를 호출할 때 형변환을 해야 한다.
```java
Iterator it = list.iterator();

while(it.hasNext()) {
	Student s = (Student)it.next();
    System.out.println(s.name);
}
```
↕
```java
Iterator<Student> it = list.iterator();
while(it.hasNext()) {
	Student s = it.next();
    System.out.println(s.name);
}

```

##### Comparable<T>와 Collections.sort()
- 클래스의 기본 정렬기준을 구현하는 Comparable인터페이스에도 제네릭스가 적용된다.

```java
    import java.util.*;

class GenericsEx3
{
	public static void main(String[] args) 
	{
		ArrayList<Student> list = new ArrayList<Student>();
		list.add(new Student("자바왕",1,1,100,100,100));
		list.add(new Student("자바짱",1,2,90,80,70));
		list.add(new Student("홍길동",2,1,70,70,70));
		list.add(new Student("전우치",2,2,90,90,90));

		Collections.sort(list); // list를 정렬한다.

		Iterator<Student> it = list.iterator();

		while(it.hasNext()) {
			Student s = it.next();
			System.out.println(s);
		}
	}
}

class Student implements Comparable<Student> { 
	String name = ""; 
	int ban = 0; 
	int no = 0; 
	int koreanScore = 0; 
	int mathScore = 0; 
	int englishScore = 0; 

	int total = 0; 

	Student(String name, int ban, int no, int koreanScore, int mathScore, int englishScore) { 
		this.name = name; 
		this.ban = ban; 
		this.no = no; 
		this.koreanScore = koreanScore; 
		this.mathScore = mathScore; 
		this.englishScore = englishScore; 

		total = koreanScore + mathScore + englishScore; 
	} 

	public String toString() { 
		return name + "\t" 
		+ ban + "\t" 
		+ no + "\t" 
		+ koreanScore + "\t" 
		+ mathScore + "\t" 
		+ englishScore + "\t" 
		+ total + "\t"; 
	} 

	public int compareTo(Student o) { 
		return o.total - this.total; 
	} 
} // end of class Student 

```

#####HashMap< K,V>
