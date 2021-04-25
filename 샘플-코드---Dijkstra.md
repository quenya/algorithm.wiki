import java.io.*;
import java.util.*;

class Node implements Comparable<Node>{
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

class Main {
    static BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
    static BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(System.out));
    public static void main(String[] args) throws IOException {        
        ArrayList<ArrayList<Node>> alist = new ArrayList<>();
        for(int i = 0; i <= 7; i++)
        {
            alist.add(new ArrayList<Node>());
        }

        alist.get(1).add(new Node(2,3));
        alist.get(1).add(new Node(3,4));
        alist.get(2).add(new Node(4,6));
        alist.get(2).add(new Node(5,1));
        alist.get(3).add(new Node(5,4));
        alist.get(3).add(new Node(6,7));
        alist.get(4).add(new Node(5,2));
        alist.get(4).add(new Node(7,5));
        alist.get(5).add(new Node(7,10));
        alist.get(6).add(new Node(7,3));
        int Dist[] = new int [8];

        for(int i = 0; i < 8; i++)
            Dist[i] = Integer.MAX_VALUE;//max값 : 연결이 안됨
        Dist[1] = 0;

        //BFS 큐 생성 -> 우선순위 큐 생성
        PriorityQueue<Node> pq = new PriorityQueue<>();
        pq.add(new Node(1,0));

        while(!pq.isEmpty())
        {
            Node now = pq.poll();
            int now_num = now.to;
            int now_dist = now.dist;
            // 제일 dist가 작은 것을 now로 꺼냄

            //now에서 갈 수 있는 점을 찾음
            for(int i = 0; i < alist.get(now_num).size(); i++)
            {
                //-> 갈 수 있는 점 alist.get(now_num).get(i);
                Node next = alist.get(now_num).get(i);
                int next_num = next.to;
                int next_dist = next.dist;

                //now를 거쳐서 next로 가는 길이 더 짧으면 갱신
                if(Dist[next_num] > Dist[now_num] + next_dist)    
                {
                    Dist[next_num] = Dist[now_num] + next_dist;
                    pq.add(new Node(next_num, Dist[next_num]));
                }
            }
        }
        for(int i = 1; i <= 7; i++)
            bw.write(i + " : " + Dist[i] + "\n");
        br.close();
        bw.close();
    }
}