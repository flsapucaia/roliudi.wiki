## Passo a passo - texto retirado de IA gratuita Gpt

_________________________________________________________________________
### 1. Adicionar Dependências no build.gradle
Primeiro, você precisa adicionar as dependências do Jetpack Navigation no arquivo build.gradle (módulo app):

dependencies {
    // Navegação para Fragments
    implementation "androidx.navigation:navigation-fragment-ktx:2.7.4"
    
    // Navegação para o componente UI (NavController, NavGraph, etc.)
    implementation "androidx.navigation:navigation-ui-ktx:2.7.4"
    
    // Navegação segura por tipos usando Safe Args (opcional, se você quiser usar Safe Args)
    classpath "androidx.navigation:navigation-safe-args-gradle-plugin:2.7.4"
}
Se for utilizar Safe Args, adicione também no topo do build.gradle do projeto:

plugins {
    id 'androidx.navigation.safeargs.kotlin'
}
Depois de adicionar as dependências, sincronize o projeto.

_________________________________________________________________________
### 2. Criar um NavGraph
O NavGraph define as telas (fragments) e as ações de navegação possíveis no seu aplicativo.

No Android Studio, vá até o diretório res/ e crie uma nova pasta chamada navigation.
Dentro da pasta navigation, crie um novo arquivo de recurso de navegação XML (ex: nav_graph.xml).
Defina seu gráfico de navegação no XML ou use o Editor de Navegação do Android Studio para adicionar destinos e ações entre eles.
Aqui está um exemplo básico de um nav_graph.xml:

<?xml version="1.0" encoding="utf-8"?>
<navigation xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/nav_graph"
    app:startDestination="@id/fragmentA">

    <fragment
        android:id="@+id/fragmentA"
        android:name="com.exemplo.app.FragmentA"
        android:label="Fragment A">
        <action
            android:id="@+id/action_fragmentA_to_fragmentB"
            app:destination="@id/fragmentB" />
    </fragment>

    <fragment
        android:id="@+id/fragmentB"
        android:name="com.exemplo.app.FragmentB"
        android:label="Fragment B" />
</navigation>

_________________________________________________________________________

### 3. Adicionar o NavHostFragment no Layout Principal
O NavHostFragment é um container onde as telas (fragments) definidas no NavGraph são exibidas. Ele precisa ser adicionado ao layout principal da sua Activity:

>  <androidx.fragment.app.FragmentContainerView
  
>      android:id="@+id/nav_host_fragment" 
>      android:layout_width="match_parent" 
>      android:layout_height="match_parent" 
>      app:navGraph="@navigation/nav_graph" 
>      app:defaultNavHost="true" 
>      android:name="androidx.navigation.fragment.NavHostFragment" />

Esse FragmentContainerView vai gerenciar a navegação entre os fragments conforme definido no seu gráfico de navegação.

_________________________________________________________________________
### 4. Configurar o NavController na Activity
Na MainActivity.kt, você precisa configurar o NavController, que gerencia a navegação entre os destinos:

import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import androidx.navigation.NavController
import androidx.navigation.fragment.NavHostFragment
import androidx.navigation.ui.setupActionBarWithNavController

class MainActivity : AppCompatActivity() {

    private lateinit var navController: NavController

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // Obtém o NavController a partir do NavHostFragment
        val navHostFragment = supportFragmentManager.findFragmentById(R.id.nav_host_fragment) as NavHostFragment
        navController = navHostFragment.navController

        // Configura o ActionBar para trabalhar com o NavController
        setupActionBarWithNavController(navController)
    }

    override fun onSupportNavigateUp(): Boolean {
        return navController.navigateUp() || super.onSupportNavigateUp()
    }
}

_________________________________________________________________________
### 5. Navegando entre Fragments
Para navegar entre os fragments usando o NavController, você pode usar o método findNavController() no fragmento e chamar a ação definida no NavGraph.

Por exemplo:

class FragmentA : Fragment(R.layout.fragment_a) {

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        // Navega para FragmentB
        view.findViewById<Button>(R.id.button_navigate).setOnClickListener {
            findNavController().navigate(R.id.action_fragmentA_to_fragmentB)
        }
    }
}

_________________________________________________________________________
### 6. (Opcional) Usar Safe Args para Passar Dados entre Fragments
Se você configurou o plugin Safe Args, você pode passar dados de maneira segura entre os fragments. Ao definir uma ação no seu NavGraph, você pode adicionar argumentos. O Android Studio irá gerar automaticamente as classes necessárias para você passar os dados.

Por exemplo:

val action = FragmentADirections.actionFragmentAToFragmentB(argumento)
findNavController().navigate(action)
E no FragmentB, você pode recuperar esse argumento:


val args: FragmentBArgs by navArgs()
val argumentoRecebido = args.argumento



### Resumo
Dependências: Adicione as dependências do Jetpack Navigation.
NavGraph: Crie e configure o gráfico de navegação.
NavHostFragment: Adicione o NavHostFragment ao layout principal.
NavController: Configure o NavController na Activity.
Navegação: Navegue entre os fragments usando o findNavController().