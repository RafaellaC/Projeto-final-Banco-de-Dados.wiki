public class ClasseModeloDAO {
    Connection conexao = null;
    PreparedStatement ptmt = null;
    ResultSet resultado = null;
    Statement envio;
    
    public ClasseModeloDAO(){   
    }
    private Connection getConnection() throws SQLException {
        Connection conexao;
        conexao = ConnectionFactory.getInstance().getConnection();
        return conexao;
    }
    public int inserirPeca(Pecas novaPeca) throws SQLException{
       try{
           String queryString = "insert into pecas(nome, precoCompra, codigo, precoVenda) values(?,?,?,?)";
           conexao = getConnection();
           ptmt = conexao.prepareStatement(queryString);
           ptmt.setString(1,novaPeca.getNome());
           ptmt.setDouble(2,novaPeca.getValorCompra());
           ptmt.setInt(3,novaPeca.getCodigo());
           ptmt.setDouble(4,novaPeca.getValorVenda());
           return ptmt.executeUpdate();
          }catch(SQLException e){
        } finally{
           finishConnection();
       }
        return 0;
    }
      public int inserirVenda(Vendas novaVenda) throws SQLException {
    try{
        String queryString = "insert into vendas(tipo, valorvenda, cpfCliente, idVenda) values(?,?,?,?)";
        conexao = getConnection();
        ptmt = conexao.prepareStatement(queryString);
        ptmt.setString(1,novaVenda.gettipo());
        ptmt.setDouble(2,novaVenda.getvalor());
        ptmt.setString(3,novaVenda.getcpfCliente());
        ptmt.setInt(4,novaVenda.getIDcompra());     
        return ptmt.executeUpdate();
            }catch (SQLException ex){
            }finally{
        finishConnection();
    }
    return 0;
    }
      public int ApagarPecaVendida(Pecas pecaVendida) throws SQLException{
        String queryString = "delete from pecas where codigo = ?";
        conexao = getConnection();
        ptmt = conexao.prepareStatement(queryString);
        ptmt.setInt(1,pecaVendida.getCodigo());
        return ptmt.executeUpdate();
      }
     public int inserirCliente(Cliente novoCliente) throws SQLException {
         try{
           String queryString = "insert into cliente(Nome, cpf) values(?,?)"; 
           conexao = getConnection();
           ptmt = conexao.prepareStatement(queryString);
           ptmt.setString(1, novoCliente.getNome());
           ptmt.setString(2,novoCliente.getCPF());
           return ptmt.executeUpdate();
         }catch (SQLException ex){
            }finally{
        finishConnection();
     }
         return 0;
     } 
     public int inserirEnd(EnderecoCliente novoEnd) throws SQLException {
         try{
           String queryString = "insert into enderecocliente(idcliente, nomeRua, nomeCidade, nomeBairro, numerocasa) values(?,?,?,?,?)"; 
           conexao = getConnection();
           ptmt = conexao.prepareStatement(queryString);
           ptmt.setInt(1,novoEnd.getIdCliente());
           ptmt.setString(2,novoEnd.getRua());
           ptmt.setString(3,novoEnd.getCidade());
           ptmt.setString(4,novoEnd.getBairro());
           ptmt.setInt(5,novoEnd.getNumeroCasa());
           return ptmt.executeUpdate();
        }catch (SQLException ex){
            }finally{
        finishConnection();
     }
         return 0;
     } 
     public int inserirContato(TelefoneCliente contato) throws SQLException {
         try{ 
          String queryString = "insert into telefonecliente (idcliente, numero, numero2) values(?,?,?)"; 
          conexao = getConnection();
          ptmt = conexao.prepareStatement(queryString);
          ptmt.setString(1,contato.getIDcliente());
          ptmt.setInt(2, contato.getnumero());
          ptmt.setInt(3, contato.getnumero2());
           return ptmt.executeUpdate();
         }catch (SQLException ex){
            }finally{
        finishConnection();
     }
         return 0;
     }
     public Pecas BuscarEstoque(String nome) throws SQLException{
         Pecas pecas = new Pecas();
         try{
         resultado = envio.executeQuery("select nome, precoVenda from pecas where nome = pneu");
         conexao = getConnection();
         String n = "Sem resultado";
         double preco = 0;
         while(resultado.next()){
             n = resultado.getString(1);
             preco = resultado.getDouble(4);
         }
         pecas.setNome(n);
         pecas.setValorVenda(preco);
         }catch(SQLException ex) {
            JOptionPane.showMessageDialog(null, ex.getMessage());
         }
         return pecas;
     }
    public void finishConnection(){
        try{
            if(ptmt != null)
                ptmt.close();
            if(conexao != null)
                conexao.close();
        }catch (SQLException  e){
        }catch (Exception e){
        }
    }
}
