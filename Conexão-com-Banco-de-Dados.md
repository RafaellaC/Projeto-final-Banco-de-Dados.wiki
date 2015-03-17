package bancodedados.Conexao;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
/**
 *
 * @author Girls
 */
public class ConnectionFactory {
    String driverClassName = "com.mysql.jdbc.Driver";
    String connectionUrl = "jdbc:mysql://localhost:3306/bancopecas";
    String Usuario = "root";
    String senha = "";
    
    private static ConnectionFactory connectionFactory = null;
    
    private ConnectionFactory(){
        try{
            Class.forName(driverClassName);
        }catch( ClassNotFoundException e){
            e.printStackTrace();
        }
    }
    public Connection getConnection() throws SQLException{
        Connection conexao = null;
        conexao = DriverManager.getConnection(connectionUrl,Usuario,senha);
        return conexao;
    }
    public static ConnectionFactory getInstance(){
        if(connectionFactory==null){
            connectionFactory = new ConnectionFactory();
        }
        return connectionFactory;
    }
    
}