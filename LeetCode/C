
public class Solution
{
    public ListNode MergeKLists(ListNode[] lists)
    {
        List<int> arrToBeSorted = new List<int>();

        for(int i = 0;i<lists.Length; i++)
        {
            ListNode p = lists[i];
            while (p != null)
            {
                arrToBeSorted.Add(p.val);
                p = p.next;
            }
        } 

         if (arrToBeSorted.Count == 0)
        {
            return null;
        }
        arrToBeSorted.Sort();

        ListNode result = new ListNode(arrToBeSorted.First());
        ListNode pr = result;
        for (int item = 1;item < arrToBeSorted.Count;item++)
        {
            pr.next = new ListNode(arrToBeSorted.ElementAt(item));
            pr = pr.next;
        }

        return result;
    }
}