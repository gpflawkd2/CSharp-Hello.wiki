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
            //** if문 **
            var num = 1;

            Console.WriteLine("0 ~ 9 사이의 값을 입력 : ");

            //입력값
            var input = Console.ReadLine();

            //ToString() : String 으로 변환
            //if (num.ToString() == input)
            //{
            //   Console.WriteLine("같은 값을 입력했습니다!");
            //}
            //else
            //{
            //    Console.WriteLine("다른 값을 입력했습니다!");
            //}

            if (num.ToString() == input)
            {
                Console.WriteLine("같은 값을 입력했습니다!");
            }
            else if (num.ToString() != input)
            {
                Console.WriteLine("다른 값을 입력했습니다!");
            }

        }
    }
}
```