public class Solution
{
    string Rep(string s, int j)
    {
        string res = "";
        for (int i = 0; i < j; i++)
        {
            res += s;
        }

        return res;
    }
    public string IntToRoman(int num)
    {
        Dictionary<int, string> pairs = new Dictionary<int, string>();
        pairs.Add(1, "I");
        pairs.Add(5, "V");
        pairs.Add(10, "X");
        pairs.Add(50, "L");
        pairs.Add(100, "C");
        pairs.Add(500, "D");
        pairs.Add(1000, "M");
        string res = "";

        int n = 1;
        while (num >= 1)
        {
            
            int current = num % 10;
            int x = (int)Math.Pow(10, n - 1);
            if (n == 4)
            {
                res = Rep("M", current) + res;
                break;
            }

            if (current > 5)
            {
                if (current == 9)
                {
                    res = pairs[1 * x] +
                    pairs[10 * x] + res;
                }
                else
                {
                    res = pairs[5 * x] + Rep(pairs[1 * x], current - 5) + res;
                }
            }
            else if (current < 5)
            {
                if (current == 4)
                {
                    res = pairs[1 * x] +
                    pairs[5 * x] + res;
                }
                else
                {
                    res = Rep(pairs[1 * x], 5 - current) + pairs[5 * x]  + res;
                }
            }
            else
            {
                res = pairs[5 *x] + res;
            }
            
            num /= 10;
            n++;

        }

        return res;

    }
}