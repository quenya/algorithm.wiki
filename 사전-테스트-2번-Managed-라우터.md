문제는 생략합니다.

Managed 라우터

N개의 라우터로 구성된 map에서, T개의 Managed 라우터를 선정하여, 최단시간의 통신시간을 구하는 것이 문제입니다.

제 알고리즘은 이렇습니다.

1) 모든 노드별로 타 노드로의 최단경로 구하기
2) T개수에 따라 모든 경우의 수 모판 구성
3) 2번의 각 case에 따른 각 노드별 Managed 라우터 선택
4) 2번의 각 case별로 구성된 라우터 그룹들의 최대시간 구하기
5) 2번의 각 case 중 최저시간 선택
6) 최저시간을 기록한 case의 시간을 출력

구현 특이사항은 다음과 같습니다.
- map : 입력받은 router간 시간
- distMap : router간 최단시간 map
- BFS : router간 최단시간 구성
- getMax : T 개수 별로 최단시간 계산. Managed 라우터 경우의 수를 입력하여, 걸리는 시간을 얻음

아쉬운 점
- T 개수에 구애받지 않고, 모두 대응 가능한 method 구현이 가능했으면 더 깔끔했을 것
- T가 3인 경우, 3중 loop를 돌게 되는데, 실제 시험에서는 timeout 가능성 내포


======================================================================================
import java.util.*;
import java.util.stream.IntStream;

public class Main {
    static int N;
    static int T;
    static int[][] map;
    static int[][] distMap;

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        N = sc.nextInt();
        T = sc.nextInt();
        map = new int[N][N];
        distMap = new int[N][N];
        for (int i = 0; i < N; i++) {
            for (int j = 0; j < N; j++) {
                map[i][j] = sc.nextInt();
                distMap[i][j] = Integer.MAX_VALUE;
            }
        }

        IntStream.range(0, N).forEach(Main::BFS);
        int min = Integer.MAX_VALUE;
        if (T == 1) {
            for (int i = 0; i < N; i++) {
                int max = getMax(i);
                if (max < min)
                    min = max;
            }
        }
        if (T == 2) {
            for (int i = 0; i < N; i++) {
                for (int j = 0; j < N; j++) {
                    if (i == j) continue;
                    int max = getMax(i, j);
                    if (max < min)
                        min = max;
                }
            }
        }
        if (T == 3) {
            for (int i = 0; i < N; i++) {
                for (int j = 0; j < N; j++) {
                    if (i == j) continue;
                    for (int k = 0; k < N; k++) {
                        if (j == k || k == i) continue;
                        int max = getMax(i, j, k);
                        if (max < min)
                            min = max;
                    }
                }
            }
        }

        System.out.println(min + " us");
        sc.close();
    }

    private static int getMax(int a, int b, int c) {
        int[] dist = new int[N];
        IntStream.range(0, N).filter(i -> i != a && i != b && i != c).forEach(i -> {
            HashMap<Integer, Integer> d = new HashMap<>();
            d.put(a, distMap[i][a]);
            d.put(b, distMap[i][b]);
            d.put(c, distMap[i][c]);
            Map.Entry<Integer, Integer> minEntry = d.entrySet().stream().min(Comparator.comparingInt(Map.Entry::getValue)).orElse(null);
            Integer minNode = minEntry.getKey();
            if (dist[minNode] < minEntry.getValue())
                dist[minNode] = minEntry.getValue();
        });
        int max = 0;
        if (max < dist[a]) max = dist[a];
        if (max < dist[b]) max = dist[b];
        if (max < dist[c]) max = dist[c];
        return max;
    }

    private static int getMax(int a, int b) {
        int[] dist = new int[N];
        IntStream.range(0, N).filter(i -> i != a && i != b).forEach(i -> {
            if (distMap[i][a] < distMap[i][b]) {
                if (dist[a] < distMap[i][a])
                    dist[a] = distMap[i][a];
            } else {
                if (dist[b] < distMap[i][b])
                    dist[b] = distMap[i][b];
            }
        });
        int max = 0;
        if (max < dist[a]) max = dist[a];
        if (max < dist[b]) max = dist[b];
        return max;
    }

    private static int getMax(int a) {
        return IntStream.range(0, N).filter(i -> i != a).map(i -> distMap[i][a]).filter(i -> i >= 0).max().orElse(0);
    }

    private static void BFS(int start) {
        Queue<Integer> nextQueue = new LinkedList<>();
        nextQueue.add(start);
        int currentDist = 0;
        while (!nextQueue.isEmpty()) {
            Integer node = nextQueue.poll();
            if (node != start)
                currentDist = distMap[start][node];
            for (int i = 0; i < N; i++) {
                if (i == node || i == start) continue;
                if (map[i][node] > 0 && currentDist + map[i][node] < distMap[start][i]) {
                    distMap[start][i] = currentDist + map[i][node];
                    nextQueue.add(i);
                }
            }
        }
    }
}
======================================================================================