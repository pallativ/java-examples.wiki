Welcome to the java-examples wiki!
` @Test
    public void BasicExample() {
        CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> "Hello");
        future.thenAccept(t -> {
            System.out.println(t + " World");
        });
    }`