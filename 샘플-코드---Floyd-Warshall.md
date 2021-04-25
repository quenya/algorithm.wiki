import java.io.*;
import java.util.*;

class Main {
static class Node implements Comparable<Node>{
    int to, dist;
    Node(int to, int dist) {
        this.to = to;
        this.dist = dist;
    }
    @Override
    public int compareTo(Node o) {
        if(dist < o.dist) return -1;
        if(dist > o.dist) return 1;
        // TODO Auto-generated method stub
        return 0;
    }
}

    static BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
    static BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(System.out));
    public static void main(String[] args) throws IOException {        
        int[][] Dist = {
            // 1 2 3 4 5 6 7
            {0,0,0,0,0,0,0,0},
            {0,0,3,4,0,0,0,0},//1
            {0,0,0,0,6,1,0,0},//2
            {0,0,0,0,0,4,7,0},//3
            {0,0,0,0,0,2,0,5},//4
            {0,0,0,0,0,0,0,10},//5
            {0,0,0,0,0,0,0,3},//6
            {0,0,0,0,0,0,0,0} //7
        };
        for(int b = 1; b <= 7; b++)
            for(int a = 1; a <= 7; a++)
                for(int c = 1; c <= 7; c++)
                    if(Dist[a][b] > 0 && Dist[b][c] > 0)
                    {
                        if(Dist[a][c] == 0) 
                            Dist[a][c] = Dist[a][b] + Dist[b][c];
                        else if(Dist[a][c] > Dist[a][b] + Dist[b][c])
                            Dist[a][c] = Dist[a][b] + Dist[b][c];
                    }
        bw.write("to: ");
        for(int i = 1; i<= 7; i++)
            bw.write(i + " ");
        bw.write("\n");
        for(int i = 1; i <= 7; i++)
        {
            bw.write(i + " : ");
            for(int j = 1; j <= 7; j++)
                bw.write(Dist[i][j] + " ");
            bw.write("\n");
        }

        br.close();
        bw.close();
    }
}