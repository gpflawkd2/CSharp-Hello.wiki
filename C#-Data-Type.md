```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApplication
{
    class Program
    {
        static void Main(string[] args)
        {
            //C# 변수타입 -> 소문자로 시작
            short shortNum = 0;
            int intNum = 0;
            double doubleNum = 0;
            float floatNum = 0;     //부동소수점 자리
            string stringText = "";
            char charText = 'a';
            bool boolVal = true;

            //.Net Framework 변수타입
            // Visual Studio에서 .Net Framework 변수는 C# 데이터 타입으로 자동 변환됨
            Int16 dotNetShort = 0;
            Int32 dotNetInt = 0;
            Int64 dotNetDouble = 0;
            String dotNetString = "";

            //최근에는 아래와 같이 var를 이용한 변수선언 방식을 주로 사용함
            var dynamicType = false;

        }
    }
}
```
