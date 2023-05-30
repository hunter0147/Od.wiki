    // 华为OD机试 - 微服务的集成测试
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        while (scanner.hasNext()) {
            int n = scanner.nextInt();
            Map<Integer, List<Integer>> roadMap = new HashMap<>();
            Map<Integer, Integer> timeMap = new HashMap<>();
            for (int i = 0; i < n; i++) {
                for (int j = 0; j < n; j++) {
                    int v = scanner.nextInt();
                    if (i == j) {
                        timeMap.put(i, v);
                    } else if (v == 1) {
                        List<Integer> list = roadMap.getOrDefault(i, new ArrayList<>());
                        list.add(j);
                        roadMap.put(i, list);
                    }
                }
            }
            int k = scanner.nextInt() - 1;
            Map<Integer, Integer> resultMap = new HashMap<>();
            resultMap.put(k, timeMap.get(k));
            TreeSet<Integer> treeSet = new TreeSet<>();
            while (!resultMap.isEmpty()) {
                Map<Integer, Integer> temp = new HashMap<>();
                for (Map.Entry<Integer, Integer> entry : resultMap.entrySet()) {
                    int key = entry.getKey();
                    int value = entry.getValue();
                    List<Integer> list = roadMap.get(key);
                    if (list == null) {
                        treeSet.add(value);
                        continue;
                    }
                    for (int i = 0; i < list.size(); i++) {
                        int re = list.get(i);
                        temp.put(re, value + timeMap.getOrDefault(re, 0));
                    }
                }
                resultMap.clear();
                resultMap.putAll(temp);
            }
            System.out.println(treeSet.last());
        }
    }
