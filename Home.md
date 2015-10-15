# 개요
ContiPerf는 JUnit4 Test case의 성능을 간단하게 측정할 수 있는 경량 유틸리티입니다.
성능 테스트를 위한 JUnitPers의 Unit Test Wrapping, 애노테이션을 이용한 JUnit4의 간단한 테스트 환경설정에 영향을 받았으며
더욱 쉽게 사용할 수 있습니다.

- 성능 요구사항, 실행 설정등을 애노테이션으로 정의
- 특정 횟수, 혹은 특정 시간 동안 반복하여 테스트할 수 있음
- 성능 요구사항은 최대, 평균, 중간 혹은 백분율 실행 시간 등을 지정할 수 있음
- 하나의 Test case를 Unit Test나 성능 테스트로 2가지 모드로 실행 가능
- Eclipse, Maven과 손쉬운 통합
- 실행 결과를 CSV 파일로 추출
- JUnit 외에는 의존성이 없는 경량 라이브러리
- 쉬운 확장

간단한 사용법
```
import org.junit.*;
import org.databne.contiperf.*;

public class SmokeTest{
	@Rule
    public ContiPerfRule cpRule = new ContiPerfRule();
    
    @Test
    @PerfTest(invocations = 1000, threads = 20)
    @Required(max = 1200, average = 250)
    public void test1() throws Exception {
    	Thread.sleep(200);
    }
}
```

@Rule로 ContiPerfRule의 인스턴스를 선언함으로 ContiPerf를 활성화합니다.
그리고 @PerfTest, @Required를 이용하여 테스트 실행의 상세를 정의할 수 있습니다.
위 예제에서 테스트 코드는 20개의 동시 스레드로 1000번 실행됩니다. 즉 각 스레드마다 50번씩 호출됩니다.
최대 실행시간은 1.2초이며 평균 실행시간은 250 밀리초 이내로 허용합니다.

ContiPerf는 새로운 테스트 인스턴스를 만들어내며 각 테스트 메서드를 위한 Setup을 하지만 모든 테스트를 호출하지는 않습니다.
ContiPerf는 test code의 성능 측정을 주목표로 삼고있으며, JUnit이나 GC는 제외됩니다.
따라서 ContiPerf는 다음과 같이 작동합니다.

Test class의 새 인스턴스가 생성되며 각 테스트 메서드의 추가적인 호출은 모두 하나의 Java object에서 이루어집니다. 우선 @Before 메서드가 호출됩니다. 그리고 테스트 메서드가 차례로 1000번을 호출되며 @After 메서드(들)이 호출됩니다. Contiperf 2는 이를 4.7 이후의 모든 JUnit에서 실행합니다.

예를 들어, 하나의 Test class 안에 두개의 test method가 있고, test1()과 test2()는 각각 2번씩 실행될 때, 그리고 @Before method는 before()를 호출하며 @After method는 after()를 호출한다고 했을 때의 실행 순서는 다음과 같습니다.

```
constructor()
before()
test1()
test1()
after()

constructor()
before()
test2()
test2()
after()
```

@PerfTest, @Required를 test class에 선언하여, 해당 클래스 내에 있는 모든 테스트 메서드를 ContiPerf로 실행되도록 설정할 수 있습니다.
```
import org.junit.*;
import org.databene.contiperf.*;

@PerfTest(invocations = 5)
@Required(max = 1200, average = 250)
public class SmokeTest{
	@Rule
    public ContiPerfRule cpRule = new ContiPerfRule();
    
    @Test
    public void test1() throws Exception{
    	Thread.sleep(200);
    }
    
    @Test
    public void test2() throws Exception{
    	Thread.sleep(150);
    }
}
```

# Test Suite 성능
Test suite는 다음의 상황에 적용될 수 있습니다.
- ContiPerf를 사용하지 않지만 반복실행되며 성능측정이 필요한 기존 코드 재사용
- ContiPerf test class내에서 공통적인 성능 제한을 정의하거나 이미 정의된 test class를 다른 시나리오에 추가할 때

JUnit은 이미 여러 Test method를 포함한 하나 이상의 Test class를 test suite에 그룹핑할 수 있도록 설계되어 있습니다.
Test suite이 실행되는 동안, test suite에 포함된 test class와 연관이 있는모든 테스트가 실행됩니다.
대부분의 JUnit사용자가 이를 그룹핑에만 사용하는 반면, ContiPerf는 ContiPerf만의 기능을 JUnit과 ContiPerf 테스트에 추가합니다.

ContiPerf Test Suite은 @RunWith, @SuiteClasses로 선언할 수 있습니다. 이 둘은 이미 선언된 @PerTest와 @Required의 설정을 따릅니다.
```
@RunWith(ContiPerfSuiteRunner.class)
@SuiteClasses(MyApplicationTest.class)
@PerfTest(invocations = 1000, threads = 30)
public static class PeakLoadTest{
}
```

@RunWith(ContiPerfSuiteRunner.class)는 suite를 실행하기 위해 항상 요구됩니다. @SuiteClasses에는 실제 테스트를 실행할 test class를 포함하고 있는 리스트를 알려줘야 합니다. @PerfTest, @Required가 모든 test에 기본값으로3 적용이 되어 있다면, 굳이 기술할 필요는 없습니다.

몇가지 제한사항이 있습니다. ContiPerf Test Suites는 기본 JUnit4 test runner를 사용하는 test class만 그룹핑합니다. @RunWith내에 다른 Ruuner가 사용되는 경우 ContiPerf가 올바르게 작동하지 않을 수도 있습니다. 여기에는 2가지 기술적인 이유가 있습니다.
- JUnit은 test suite에서 @Rule을 그룹핑된 테스트들에 전파하지 않습니다.
- JUnit은 initiatino, setup, teardown, result tracking을 하나의 테스트 메서드 호출로 규정하고 있습니다. 몇 천, 몇 백의 성능 테스트 코드가 호출된다면 이는 과부하를 유발할 수 있으며 따라서 성능테스트에 부적합해집니다.

# 대기 시간
사용자 친숙한 동작을 위해, timer를 사용할 수 있습니다(하지만 각각의 호출 사이에 대기 시간을 유발할 수 있습니다)
ContiPerf는 미리 작성된 몇가지의 timer가 있으며(ConstantTimer, RandomTimer, CumulatedTimer) 손쉽게 커스텀 타이머를 작성할 수 있습니다.

예를 들어, 다음과 같은 코드에서
```
@PerfTest(invocations = 1000, threads = 10, timer = RandomTimer.class, timerParams = {30, 80})
```
ContiPerf는 테스트 메서드의 스레드를 30밀리초에서 80밀리초 사이에 난수 밀리초 단위로 간격을 두며 실행합니다.

# ramp-up, warm-up time
테스트 컴포넌트 혹은 시스템이 과부화 되었을 때, ramp-up time을 활용할 수 있습니다. 해당 시간동안에는 하나의 thread로 테스트가 실행됩니다. ramp-up이 지나 두번째 Thread가 추가되며, 이를 정의된 Thread의 수를 채울때까지 반복합니다. 모든 thread가 동작하는 시간은 duration으로 선언합니다.
```
@PerfTest(threads = 10, duration = 60000, rampUp = 1000)
```
위 코드는 하나의 thread로 시작해서 10개의 thread가 동작하기까지 매초마다 하나의 thread를 늘려갑니다. 그리고 thread의 수가 10개가 되면 60초동안 실행됩니다. 즉, 테스트의 총 동작시간은 69초가 됩니다.
모든 thread가 동작하는 시간만을 측정하기 위해서는 warmUp을 선언합니다. 다음과 같이 선언할 수 있습니다.
```
@PerTest(threads = 10, duration = 60000, rampUp = 1000, warmUp = 9000)
```

# test method 병렬 실행
ContiPerf는 test class내의 test method를 병렬로 실행시킬 수 있습니다.
```
@RunWith(ParallelRunner.class)
public class ParallelRunnerTest{
	@Rule public ContiPerfRule cpRule = new ContiPerfRule();
    
    @Test
    @PerfTest(duration = 2000, threads = 3, timer = ConstantTimer.class, timerParams= {1200})
    public void test1() throws Exception{
    	System.out.println("test1");
    }
    
    @Test
    @PerfTest(duration = 3000, threads = 2, timer = ConstantTimer.class, timerParams= {700})
    public void test2() throws Exception{
    	System.out.println("test2");
    }
}
```

# Maven 통합
```
  <dependencies>
  	<dependency>
    	<groupId>junit</groupId>
        <artifactId>junit</artifactId>
        <version>4.7</version>
        <scope>test</scope>
    </dependency>
    
  	<dependency>
    	<groupId>org.databene</groupId>
        <artifactId>contiperf</artifactId>
        <version>2.1.0</version>
        <scope>test</scope>
    </dependency>
  </dependencies>
```
JUnit이 @Rule이 적용된 ContiPerfRule이 선언된 test를 실행할때 자동으로 실행됩니다.

다음과 같이 성능 측정을 하지 않도록 테스트를 실행할 수 있습니다.
`mvn test -DargLine="-Dcontiperf.active=false"`

# 성능 테스트 실행 설정
```
@PerfTest(invocations = 300) : 테스트를 300회 실행한다. Thread의 갯수와는 관계없음. 기본값은 1이다.
@PerfTest(threads = 30) : 30개의 thread에서 동시에 실행한다. invocations의 총합은 골고루 각 thread에 분배된다.
						invocations=300, thread=30인 경우 각 thread별로 10번식 실행한다. 기본값은 1이다.
@PerfTest(duration = 20000) : 20000밀리초동안 반복해서 실행한다.
```

# 성능 요구사항 설정
```
@Required(throughput = 20) : 초당 20회 이상 실행되어야함.
@Required(average = 50) : 평균 50밀리초 이하로 실행되어야함.
@Required(median = 45) : 50%가 실행되었을때 걸린 시간이 45밀리초 이하여야한다.
@Required(max = 2000) : 한번의 호출이 최대 2000밀리초 이하여야 한다.
@Required(totalTime = 5000) : 실행시간의 총합이 5000밀리초 이하여야 한다.
@Required(percentile90 = 3000) : 90%가 실행되었을때 걸린 시간이 3000밀리초보다 작아야한다.
@Required(percentile95 = 5000) : 95%가 실행되었을때 걸린 시간이 5000밀리초보다 작아야한다.
@Required(percentiles = "66:200,96:500") : 66% 실행되었을때 걸린 시간이 200밀리초보다 작아야하며 96% 실행되었을때 걸린 시간이
										500밀리초보다 작아야한다.
```

# ContiPerf Report
mvn test를 통해 테스트가 실행되었을 때 target/contiperf-report/index.html을 통해 각 테스트별 그래프를 볼 수 있다.