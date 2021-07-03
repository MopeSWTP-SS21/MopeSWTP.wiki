package Server;

import Server.Compiler.ICompilerAdapter;
import Server.Compiler.OMCAdapter;
import org.eclipse.lsp4j.*;
import org.eclipse.lsp4j.services.*;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.io.FileInputStream;
import java.io.InputStream;
import java.util.Properties;
import java.util.concurrent.CompletableFuture;

public class MopeLSPServer implements ModelicaLanguageServer
{
    private static final Logger logger = LoggerFactory.getLogger(MopeLSPServer.class);
    private LanguageClient client;
    private MopeDocumentService documentService;
    private MopeWorkspaceService workspaceService;
    private MopeModelicaService modelicaService;
    private static ICompilerAdapter compiler;
    private ConfigObject cfg;
    private String path;

    public MopeLSPServer(ConfigObject config){
        Properties prop = new Properties();
        String configPath = "src/main/java/Server/server.config";
        try {
            InputStream configStream = new FileInputStream(configPath);
            prop.load(configStream);
            path = prop.getProperty("server.path");
        } catch (Exception e){
            e.printStackTrace();
        }
        this.compiler = new OMCAdapter(path, "us", "mope_local" );
        this.workspaceService = new MopeWorkspaceService(compiler);
        this.documentService = new MopeDocumentService(compiler);
        this.modelicaService = new MopeModelicaService(compiler);
        this.cfg = config;
    }


    @Override
    public CompletableFuture<InitializeResult> initialize(InitializeParams params) {
        InitializeResult result = new InitializeResult(new ServerCapabilities());

        logger.info("Server->initialize triggerd");
        compiler.connect();

        this.client.showMessage(new MessageParams(MessageType.Info, "Hallo vom Server") );
        return CompletableFuture.supplyAsync(()->result);
    }

    @Override
    public CompletableFuture<Object> shutdown() {
        logger.info("server->shutdown");
        return CompletableFuture.supplyAsync(() -> null);
    }

    @Override
    public void exit() {
        System.exit(0);
        System.out.println("server->exit");
    }

    @Override
    public TextDocumentService getTextDocumentService() {
        return this.documentService;
    }

    @Override
    public WorkspaceService getWorkspaceService() {
        return this.workspaceService;
    }

    @Override
    public ModelicaService getModelicaService() { return this.modelicaService; }

    @Override
    public void connect(LanguageClient client) {
        logger.info("server->Connect");
        this.client = client;
        logger.info("Added Client to Server");
    }
}