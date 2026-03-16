# App-Apple-

Abaixo, você encontrará um exemplo de código para um aplicativo simples de lista de tarefas usando SwiftUI e Combine com arquitetura MVVM.

# Estrutura do Projeto

1. Modelo (Model):

```swift
import Foundation

struct Task: Identifiable {
    let id = UUID()
    var title: String
    var isCompleted: Bool
}
```

2. ViewModel (ViewModel):

```swift
import Foundation
import Combine

class TaskListViewModel: ObservableObject {
    @Published var tasks: [Task] = []
    
    func addTask(title: String) {
        let newTask = Task(title: title, isCompleted: false)
        tasks.append(newTask)
    }
    
    func removeTask(at index: Int) {
        tasks.remove(at: index)
    }
    
    func toggleCompletion(for index: Int) {
        tasks[index].isCompleted.toggle()
    }
}
```

3. Interface do Usuário (View):

```swift
import SwiftUI

struct ContentView: View {
    @StateObject private var viewModel = TaskListViewModel()
    @State private var newTaskTitle: String = ""
    
    var body: some View {
        NavigationView {
            VStack {
                TextField("Nova Tarefa", text: $newTaskTitle)
                    .textFieldStyle(RoundedBorderTextFieldStyle())
                    .padding()
                
                Button(action: {
                    viewModel.addTask(title: newTaskTitle)
                    newTaskTitle = ""
                }) {
                    Text("Adicionar Tarefa")
                }
                .padding()
                
                List {
                    ForEach(viewModel.tasks.indices, id: \.self) { index in
                        HStack {
                            Text(viewModel.tasks[index].title)
                            Spacer()
                            Button(action: {
                                viewModel.toggleCompletion(for: index)
                            }) {
                                Image(systemName: viewModel.tasks[index].isCompleted ? "checkmark.circle.fill" : "circle")
                            }
                        }
                    }
                    .onDelete(perform: { indexSet in
                        indexSet.map { viewModel.removeTask(at: $0) }
                    })
                }
            }
            .navigationTitle("Lista de Tarefas")
            .navigationBarItems(trailing: EditButton())
        }
    }
}

@main
struct TaskApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

# Explicações:

- Modelo: `Task` representa uma tarefa com um título e um estado de conclusão. Cada tarefa possui um identificador único.
- ViewModel: `TaskListViewModel` gerencia a lista de tarefas, permitindo adicionar, remover e alternar o estado de conclusão das tarefas. Ele utiliza o `@Published` para que as mudanças sejam refletidas na View automaticamente.
- View: `ContentView` permite ao usuário adicionar novas tarefas, exibir a lista de tarefas, e alternar ou remover tarefas existentes. Um `TextField` é usado para inserção de novas tarefas, e um `List` exibe as tarefas.

# Considerações Finais

Esse é um exemplo básico, mas você pode expandi-lo e adaptá-lo conforme necessário, adicionando funcionalidades como persistência de dados usando `UserDefaults` ou explorando outras opções mais avançadas, como Core Data.
