#Tem Remédio Aí - Folha de estilo

<a name="summary1"></a>
<a name="summary2"></a>
<a name="summary3"></a>
<a name="summary4"></a>
<a name="summary5"></a>
<a name="summary6"></a>
<a name="summary7"></a>

Este documento é um conjunto de convenções de código para ser usado no projeto Tem Rémedio Aí.

### SUMÁRIO
1. [Convenções de nomenclatura](#head1)<br />
2. [Formatação](#head2)<br />
3. [Comentários](#head3)<br />
4. [Declarações](#head4)<br />
5. [Instruções](#head5)<br />
6. [Boas Práticas](#head6)<br />
7. [Exceções](#head7)<br /> 

<a name="head1"></a>
### 1. CONVENÇÕES DE NOMENCLATURA:
###### [Summary](#summary1)
<p>Convenções de nomenclatura tornam os programas mais compreensíveis, tornando-os mais fáceis de ler. Eles também podem dar informação sobre a função de identificador, por exemplo, quando quer se tratar de uma constante, pacote, ou classe que podem ser úteis para a compreensão do código.</p>


**1.1.** Classes e Interfaces <br /> <br />
Os nomes de classe devem ser substantivos, em PascalCase. Tente manter seus nomes de classe simples e descritivo.

```Java
// good example
public class SplashScreenActivity extends Activity {
```
```Java
// bad examples
public class splashScreenActivity extends Activity {
public class splash_screen_activity extends Activity {
public class SPLASH_SCREEN_AVTIVITY extends Activity {
```

**1.2.** Métodos <br /> <br />
Os métodos devem ser verbos, em camelCase com a  primeira letra minúscula.

```Java
// good example
protected void onCreate(Bundle savedInstanceState) {
```
```Java
// bad examples
protected void OnCreate(Bundle savedInstanceState) {
protected void on_create(Bundle savedInstanceState) {
protected void ON_CREATE(Bundle savedInstanceState) {
```

**1.3.** Variáveis <br /> <br />
Variáveis não constantes devem ser declaradas em camelCase com uma primeira letra minúscula. Os nomes das variáveis ​​não devem começar com sublinhado _ ou sinal de dólar $. O nome das variáveis ​​deve ser curto, mas significativo. Exceto variáveis i para looping, nenhuma variável deve ser composta por apenas uma letra.

```Java
// good example
private EditText mEmailView;
```
```Java
// bad examples
private EditText _mEmailView;
private EditText $mEmailView;
private EditText mEmVi;
private EditText e;
```

**1.4.** Constantes <br /> <br />
Os nomes de variáveis declaradas constantes devem ser todas em SCREAMING_SNAKE_CASE.

```Java
// good example
private static final int WAIT_TIME = 2000;
```
```Java
// bad examples
private static final int waitTime = 2000;
private static final int wait_time = 2000;
private static final int WAITTIME = 2000;
```

**1.5.** Siglas <br /> <br />
Tratamento de siglas.

```Java
// good example
public static List<UBS> dataUbs;
```
```Java
// bad example
public static List<UBS> dataUBS;
```

<a name="head2"></a>
### 2. FORMATAÇÃO:
###### [Summary](#summary2)

**2.1.** O recuo deve ter 4 espaços em branco ou um “tab” de 4 espaços;

```Java
// good example
for (int i = 0; i < filterList.size(); i++) {
    if(filterList.get(i).getUbsName().toUpperCase().contains(constraint)) {
        filteredUBSs.add(filterList.get(i));
```
```Java
// bad example
for (int i = 0; i < filterList.size(); i++) {
if(filterList.get(i).getUbsName().toUpperCase().contains(constraint)) {
filteredUBSs.add(filterList.get(i));
```

**2.2.** Antes e depois de operadores matemáticos ( +, -, *, /, % ), lógicos ( &&, ||, ==, !=, <=, >=, >, < ) e atribuições ( = ) é obrigatório usar 1 espaço em branco;

```Java
// good example
if (notificationList.size() >= 1) {
```
```Java
// bad example
if (notificationList.size()>=1) {
```

**2.3.** Em operações de atribuição ++ e --, não é necessário um espaço em branco entre o atributo e o operador;

```Java
// good example
i++
```
```Java
// bad example
i ++
```

**2.4.** Antes e depois de “{ }” é obrigatório a adição de 1 espaço;

```Java
// good example
public String toString() { return getString(getTitleMedicineName()); }
```
```Java
// bad example
public String toString(){return getString(getTitleMedicineName());}
```

**2.5.** Antes de “(“ e “[“ ou “]“ e “)” não é necessário um espaço em branco;

```Java
// good example
public String getUserInform()
```
```Java
// bad example
public String getUserInform ()
```

**2.6.** As linhas devem ter no maximo 80 caracteres.

```Java
// good example
builder.setMessage("Usuario logado como " + currentUser.getUsername() 
                 + ", deseja sair dessa conta?");
```
```Java
// bad example
builder.setMessage("Usuario logado como " + currentUser.getUsername() + ", deseja sair dessa conta?");
```

**2.7.** Para separação de grupos lógicos, utilize uma linha em branco.

```Java
// good example
ViewPager mViewPager = (ViewPager) findViewById(R.id.container);
mViewPager.setAdapter(tabAdapter);

Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
setSupportActionBar(toolbar);
```
```Java
// bad example
ViewPager mViewPager = (ViewPager) findViewById(R.id.container);
mViewPager.setAdapter(tabAdapter);
Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
setSupportActionBar(toolbar);
```

**2.8.** A chave de abertura deve estar na mesma linha da função, em laços, estrutura condicional, classes e metodos e a chave de fechamento deve estar em um nível depois da última linha do código referente aquela estrutura.

```Java
// good example
if (validateInform()) {
```
```Java
// bad example
if (validateInform()) 
{
```

<a name="head3"></a>
### 3. COMENTÁRIOS:
###### [Summary](#summary3)
<p>Programas em Java podem ter dois tipos de comentários: **comentários de implementação** e **comentários de documentação**. Os comentários de implementação são aqueles delimitados por /*...*/, e //. Os comentários de documentação (conhecido como "comentários doc") são delimitadas por /**...*/. 
<p>Comentários de documentação podem ser extraídos para arquivos HTML usando a ferramenta javadoc</p> Os comentários de implementação são destinadas para comentar a código ou para comentários sobre a implementação particular. Comentários de documentação são destinadas a descrever a especificação do código de uma perspectiva livre de implementação para ser lido por desenvolvedores.</p>
<p>Os comentários devem conter apenas informações que é relevante para a leitura e compreensão do programa.</p>
<p>Nota: A frequência dos comentários às vezes reflete má qualidade do código. Quando você se sentir compelido a adicionar um comentário, considere reescrever o código para torná-lo mais claro.</p>

**3.1.** Comentários de cabeçalho são usados para fornecer descrições de arquivos. É utilizado no início de cada ficheiro.

```Java
// good example
/**
 * Medicine.java to define Remedio
 * Used to get data of medicine from Parse
 */
```
```Java
// bad example
Nenhuma descrição
```

**3.2.** Comentários curtos podem aparecer em uma única linha recuado ao nível do código que se segue e devem ser iniciados por letra maiuscula.

```Java
// good example
// Do stuff with the user
AlertDialog.Builder builder = new AlertDialog.Builder(this);
```
```Java
// bad example
    // do stuff with the user
AlertDialog.Builder builder = new AlertDialog.Builder(this);
```

**3.3.** Comentários muito curtos podem aparecer na mesma linha que o código que descrevem, mas deve ser deslocado longe o suficiente para separá-los a partir das declarações e se iniciam com letra minuscula.

```Java
// good example
startActivity(loginActivity);          // inicia a loginActivity
```
```Java
// bad example
startActivity(loginActivity);// inicia a loginActivity
```

**3.4.** É necessário uma linha em branco depois de abrir um comentário de 2 linhas ou mais dentro de  /* … */.

```Java
// good example
/**
 * Medicine.java to define Remedio
 * Used to get data of medicine from Parse
 */
```
```Java
// bad example
/** Medicine.java to define Remedio
 * Used to get data of medicine from Parse
 */
```

**3.5.** Comentários de documentação descrevem classes Java, interfaces, construtores, métodos e campos. Cada comentário doc é definido dentro dos delimitadores de comentários /**...*/, com um comentário por classe, interface ou membro. Este comentário deve aparecer imediatamente antes da declaração.

```Java
// good example
/**
* getMedicineSESCode get the medicine code in "Secretaria de Estado de Saúde"
* @return string representing code of medicine
*/
```
```Java
// bad example
Sem comentário
```

**3.6.** Comentários devem ser escritos na linhagem usada para nomear variáveis, métodos, etc.

```Java
// good example
// Reset errors.
mNameView.setError(null);
```
```Java
// bad example
// Reseta erros.
mNameView.setError(null);
```

**3.7.** Comentários com uma única linha devem usar // e com mais uma linha devem usar /* … */.

```Java
// good example
// Store values at the time of the login attempt.
```
```Java
// bad example
// getMedicineDescription to get the nome of the medicine from database
// @return string representing the name of the medicine
```

<a name="head4"></a>
### 4. Declarações:
###### [Summary](#summary4)

**4.1.** Uma declaração por linha é recomendado. Não coloque tipos diferentes na mesma linha.

```Java
// good example
CardListAdapterMedicine adapter;
List<Medicine> filterList;
```
```Java
// bad example
CardListAdapterMedicine adapter; List<Medicine> filterList, testList;
```

**4.2.** Inicialize variáveis locais onde eles são declarados sempre que possível.

```Java
// good example
private UserLoginTask mAuthTask = null;
```
```Java
// bad example
private UserLoginTask mAuthTask;
```

<a name="head5"></a>
### 5. INSTRUÇÕES:
###### [Summary](#summary5)

**5.1.** Cada linha deve conter no máximo um comunicado.

```Java
// good example
AlertDialog dialog = builder.create();
dialog.show();
```
```Java
// bad example
AlertDialog dialog = builder.create(); dialog.show();
```

**5.2.** A instrução de return com um valor não deve usar parênteses, a menos que eles fazem o valor de retorno mais evidente de alguma forma.

```Java
// good example
return true;
```
```Java
// bad example
return (true);
```

**5.3.** As instruções if-else, do-while e try-catch devem seguir as seguintes formatações.

```Java
// good example
instrução (condição) {
    ...
} próxima instrução referente ao fluxo {
   ...
}
```
```Java
// bad example
instrução (condição) {
    ...
} 
próxima instrução referente ao fluxo {
   ...
}
```

**5.4.** A instrução switch deve ter a seguinte forma.

```Java
// good example
switch (item.getItemId()) {
    case R.id.action_about:
        Intent aboutActivity = new Intent(this, AboutActivity.class);
        startActivity(aboutActivity);
        break;
    default:
        /* Nothing to do */
        break;
}
```
```Java
// bad example
switch (item.getItemId()) {
case R.id.action_about:
    Intent aboutActivity = new Intent(this, AboutActivity.class);
    startActivity(aboutActivity);
    break;
default:
    /* Nothing to do */
    break;
}
```

<a name="head6"></a>
### 6. BOAS PRÁTICAS:
###### [Summary](#summary6)

**6.1.** Números ou strings não pode ser utilizado para indicar valores discretos.

```Java
// good example
switch (item.getItemId()) {
    case R.id.action_about:
        Intent aboutActivity = new Intent(this, AboutActivity.class);
        startActivity(aboutActivity);
        break;
    default:
        /* Nothing to do */
        break;
}
```
```Java
// bad example
switch (item.getItemId()) {
    case 1:
        Intent aboutActivity = new Intent(this, AboutActivity.class);
        startActivity(aboutActivity);
        break;
    default:
        /* Nothing to do */
        break;
}
```

**6.2.** Use constantes em vez de números fixos e strings no código.

```Java
// good example
private static final int LATITUDE_ZOOM = 13;
mMap.moveCamera(CameraUpdateFactory.newLatLngZoom(latLngValues, LATITUDE_ZOOM));
```
```Java
// bad example
mMap.moveCamera(CameraUpdateFactory.newLatLngZoom(latLngValues, 13));
```

<a name="head7"></a>
### 7. EXCEÇÕES:
###### [Summary](#summary7)

**7.1.** Exceptions should not be ignored.

**7.2.** Generic exception should not be catched.