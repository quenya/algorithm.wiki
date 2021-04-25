import java.io.*;
import java.util.*;

public class Main {
    static BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
    static BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(System.out));
    static int arr[];
    static int suml[];
    public static void main(String[] args) throws IOException {
        /*
        입력 형태
        첫 번째 줄에 숫자의 개수 n 입력
        두 번째 줄에 n개의 수가 공백을 기준으로 입력
        세 번째 줄에 left~right합을 구하고자 하는 left와 right가 공백으로 구분되어 입력
        ex.
        입력 
        5
        1 2 3 4 5
        1 3
        출력
        9
        */
        StringTokenizer st = new StringTokenizer(br.readLine());
        int n = Integer.parseInt(st.nextToken()); // 숫자의 총 개수
        arr = new int[n]; // 숫자들을 기록한 배열
        suml = new int[n]; // 0 ~ index까지의 합을 저장한 배열
        st = new StringTokenizer(br.readLine());
        for(int i = 0; i < n; i++)
        {
            arr[i] = Integer.parseInt(st.nextToken());
            if(i == 0) suml[0] = arr[0];
            else suml[i] = suml[i - 1] + arr[i];
        }
        st = new StringTokenizer(br.readLine());
        int left = Integer.parseInt(st.nextToken());
        int right = Integer.parseInt(st.nextToken());
        int left_to_right = suml[right] - suml[left] + arr[left];
        bw.write(left_to_right + "");
        bw.close();
        br.close();
    }
}