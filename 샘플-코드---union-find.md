import java.io.*;
import java.util.*;

public class Main {
    static BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
    static BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(System.out));
    static int parents[];

    public static int Find(int a)
    {
        if(parents[a] == a)
            return a;
        return parents[a] = Find(parents[a]);
    }

    public static void Union(int a, int b)
    {//1단계 : a와 b의 조상들을 찾음
        int pa = Find(a);
        int pb = Find(b);
        parents[pb] = pa;
    }

    public static void main(String[] args) throws IOException {
        parents = new int[10];
        for(int i = 0; i < 10; i++)
        {
            parents[i] = i;
        }// 서로가 모두 조상이다라고 세팅

        Union(1,3);
        Union(4,5);
        Union(6,7);
        Union(8,9);

        if(Find(3) == Find(4))
            bw.write("3 == 4\n");
        else
            bw.write("3 != 4\n");
        if(Find(1) == Find(3))
            bw.write("1 == 3\n");
        else
            bw.write("1 != 3\n");

        Union(1, 5);

        if(Find(3) == Find(4))
            bw.write("3 == 4\n");
        else
            bw.write("3 != 4\n");

        bw.close();
        br.close();
    }
}