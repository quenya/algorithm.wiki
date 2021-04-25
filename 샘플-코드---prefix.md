import java.io.*;
import java.util.*;

public class Main {
    static BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
    static BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(System.out));
    static int arr[];
    static int suml[];
    public static void main(String[] args) throws IOException {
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