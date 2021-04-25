import java.io.*;
import java.util.*;

public class Main {

    static BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
    static BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(System.out));
    static int MAP[][];

    public static void main(String[] args) throws IOException {
        /*
        int arr[] = {41853,1532,497863,87416,564897,4865132,498561,18456,47851};

        Arrays.sort(arr);
        */
        int arr[] = {1, 3, 5, 7,9, 10, 10, 10, 10, 10, 11,13,15,17,19};
                   //0  1  2  3 4   5   6   7   8   9

        int target = 10;
        int index = -1;
        int s = 0;
        int e = 10;
        while (s <= e) {
            int mid = (s + e) / 2;
            if (arr[mid] < target) {
                s = mid + 1;
            } else if (arr[mid] >= target) {
                index = mid;
                e = mid - 1;
            }
        }
        bw.write(index + "");
        bw.close();
        br.close();
    }
}