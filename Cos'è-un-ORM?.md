Object-Relational Mapping (ORM) è una tecnica di programmazione che favorisce l'integrazione di sistemi software aderenti al paradigma della programmazione orientata agli oggetti con sistemi RDBMS.

In C# un esempio di ORM è il linguaggio LINQ

Esempio:

[Table(Name="Cliente")]
public class Cliente
{
    [Column(IsPrimaryKey = true)]
    public int row_id { get; set; }

    [Column]
    public string Nome { get; set; }

    [Column]
    public string CodiceFiscale { get; set; }

}

public class DB: DataContext
{
    public Table<Cliente> cliente;
    public DB(string connection) : base(connection) { }
}

public static class DBHelper
{
    public static List<Cliente> getAllCustomers()
    {
        DB db = new DB(GetConnectionString());
        var customers = db.cliente.Select(row => row);
        return cliente.ToList();
    }
}