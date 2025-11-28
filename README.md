# prac12
import java.util.HashMap;

class Client {
    private String username;
    private String password;
    private boolean isAuthenticated = false;

    public Client(String username, String password) {
        this.username = username;
        this.password = password;
    }

    public boolean authenticate(String user, String pass) {
        if (this.username.equals(user) && this.password.equals(pass)) {
            isAuthenticated = true;
            return true;
        }
        return false;
    }

    public String getName() {
        return username;
    }
}

class Sklad {
    private HashMap<String, Integer> stock = new HashMap<>();

    public Sklad() {
        stock.put("Laptop", 5);
        stock.put("Mouse", 10);
    }

    public boolean checkAvailability(HashMap<String, Integer> items) {
        for (String item : items.keySet()) {
            if (!stock.containsKey(item) || stock.get(item) < items.get(item)) {
                return false;
            }
        }
        return true;
    }

    public void startAssembly(String orderId) {
        System.out.println("Склад: Получено уведомление. Начинается сборка заказа " + orderId);
    }
}

class PaymentGateway {
    public boolean processPayment(double amount) {
        if (amount > 0) {
            return true;
        }
        return false;
    }
}

class OnlineOrder {
    private String orderId;
    private Client client;
    private double totalAmount;
    private HashMap<String, Integer> items = new HashMap<>();
    private String status = "CREATED";

    public OnlineOrder(String orderId, Client client, HashMap<String, Integer> items, double totalAmount) {
        this.orderId = orderId;
        this.client = client;
        this.items = items;
        this.totalAmount = totalAmount;
    }

    public void confirm() {
        this.status = "CONFIRMED";
        System.out.println("Система: Заказ " + orderId + " подтвержден.");
    }

    public double getTotalAmount() {
        return totalAmount;
    }

    public HashMap<String, Integer> getItems() {
        return items;
    }

    public String getId() {
        return orderId;
    }
}

public class ECommerceSequence {
    public static void main(String[] args) {
        
        Client user = new Client("User123", "pass123");
        Sklad warehouse = new Sklad();
        PaymentGateway gateway = new PaymentGateway();
        
        System.out.println("Пользователь: Входит в систему.");

        if (user.authenticate("User123", "pass123")) {
            System.out.println("Система: Авторизация успешна.");

            HashMap<String, Integer> cart = new HashMap<>();
            cart.put("Laptop", 1);
            cart.put("Mouse", 2);

            System.out.println("Пользователь: Добавляет товары в корзину и подтверждает заказ.");

            OnlineOrder order = new OnlineOrder("ORD-001", user, cart, 374000.0);

            boolean isAvailable = warehouse.checkAvailability(order.getItems());

            if (isAvailable) {
                System.out.println("Склад: Товары доступны.");
                order.confirm();
                
                String paymentType = "Online"; 

                System.out.println("Пользователь: Выбирает способ оплаты: " + paymentType);

                if (paymentType.equals("Online")) {
                    System.out.println("Система: Отправляет запрос платежному шлюзу.");
                    
                    if (gateway.processPayment(order.getTotalAmount())) {
                        System.out.println("Платежный шлюз: Платеж успешен.");
                        System.out.println("Система: Отправляет подтверждение заказа Пользователю.");
                        
                        warehouse.startAssembly(order.getId());
                    } else {
                        System.out.println("Платежный шлюз: Платеж отклонен.");
                        System.out.println("Система: Сообщает Пользователю о необходимости повторить оплату.");
                    }
                } else if (paymentType.equals("COD")) {
                    System.out.println("Система: Заказ оформлен. Оплата при доставке.");
                    warehouse.startAssembly(order.getId());
                }
            } else {
                System.out.println("Склад: Товары недоступны.");
                System.out.println("Система: Предлагает Пользователю изменить корзину.");
            }
        } else {
            System.out.println("Система: Ошибка авторизации.");
        }
    }
}
