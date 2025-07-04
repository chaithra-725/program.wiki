
import org.eclipse.jetty.server.Server;
import org.eclipse.jetty.server.Request;
import org.eclipse.jetty.server.handler.AbstractHandler;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.io.PrintWriter;

public class HotstartWebPage {

    public static void main(String[] args) throws Exception {
        Server server = new Server(8080);
        server.setHandler(new HotstartHandler());
        server.start();
        System.out.println("Server started on http://localhost:8080/");
        server.join();
    }

    public static class HotstartHandler extends AbstractHandler {
        @Override
        public void handle(String target, Request baseRequest,
                           HttpServletRequest request, HttpServletResponse response)
                throws IOException {

            response.setContentType("text/html;charset=utf-8");
            response.setStatus(HttpServletResponse.SC_OK);
            baseRequest.setHandled(true);

            PrintWriter out = response.getWriter();

            String name = request.getParameter("username");

            out.println("<html><head><title>Hotstart Java Web</title></head><body>");
            if (name != null && !name.trim().isEmpty()) {
                out.println("<h1>Hello, " + name + "!</h1>");
                out.println("<a href='/'>Back</a>");
            } else {
                out.println("<h1>Welcome to the Hotstart Web Page</h1>");
                out.println("<form method='get'>");
                out.println("Enter your name: <input type='text' name='username' />");
                out.println("<input type='submit' value='Start' />");
                out.println("</form>");
            }
            out.println("</body></html>");
        }
    }
}